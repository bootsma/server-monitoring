# Central monitoring

Run one Prometheus database, Grafana, and Alertmanager on a monitoring machine.
Install exporters on each Linux Proxmox host or guest that you want to monitor.
Prometheus pulls metrics from the exporters on the internal monitoring network.

## Install on the monitoring machine

Run commands from the repository root. Docker Engine and Docker Compose must
already be installed. NVIDIA drivers and the container runtime are only needed
on machines running the GPU exporter.

```sh
install -d -m 0700 .monitoring-secrets
test -f .monitoring-secrets/grafana-admin-password ||
  (umask 077; openssl rand -hex 24 > .monitoring-secrets/grafana-admin-password)
chmod 0444 .monitoring-secrets/grafana-admin-password
docker compose -p monitoring-central -f compose.central.yml up -d
```

The private directory limits host access. The mounted file is readable by
Grafana's container user. Use this file for the first login as `admin`.
Changing the file does not reset the password of an initialized Grafana instance.
Use a private reverse proxy with TLS or an SSH tunnel to access Grafana on
port 3000. Prometheus on port 9090 is for operators. Both ports bind to loopback
by default. Alertmanager also binds to loopback on port 9093 for managing
silences. To change the Prometheus or Grafana bind address or port, set `MONITORING_BIND_ADDRESS`,
`GRAFANA_PORT` or `PROMETHEUS_PORT` in the shell or Compose `.env`.

The central stack uses new Docker volumes. An existing single-host deployment can
keep using the original Compose file. If migrating, plan a separate window and
storage migration for any history or Grafana state you need to retain. Start with
30 days of retention and size storage for the number of targets and series.
Override it with `PROMETHEUS_RETENTION`.

## Install exporters and add targets

On each monitored machine, replace the example address with its monitoring-facing
IP address. Allow incoming TCP 9100 from the central Prometheus machine only.

```sh
sudo install -d -m 0755 /var/lib/node_exporter/textfile_collector
EXPORTER_BIND_ADDRESS=192.0.2.11 docker compose -p monitoring-exporters -f compose.exporters.yml up -d
```

For a Linux machine that has a visible GPU, compatible drivers, and the NVIDIA
container runtime, add the GPU exporter using the same address. Permit TCP 9400
from the monitoring machine only. With passthrough, check the guest that owns the
GPU for telemetry.

```sh
EXPORTER_BIND_ADDRESS=192.0.2.21 docker compose -p monitoring-exporters -f compose.exporters.yml --profile gpu up -d
```

On the **monitoring machine**, copy the sample target files as needed, substituting
real exporter addresses before registering them. Use a distinct filename such as
`node-pve.yml` or `gpu-project-vms.yml`. If running the optional Slurm exporter,
register its reachable endpoint in a `slurm-*.yml` file using the same format.
Retain the existing Prometheus job names for the bundled dashboards. Label
targets with a meaningful machine name and scope (host or guest).

Prometheus discovers changes in the mounted targets directory without a restart.
Confirm each target is **UP** on the Prometheus Targets page and select the
relevant instance in Grafana. For retired VMs, remove their targets. For planned
downtime, use a time-limited silence in Alertmanager.

## Configure and verify alert delivery

The bundled Alertmanager configuration groups alerts but has no external receiver.
For a pilot notification route, copy it to `alertmanager/alertmanager.local.yml`,
replace the local receiver with an approved email or webhook destination, and set
`ALERTMANAGER_CONFIG=./alertmanager/alertmanager.local.yml` when running Compose.
For example, under the receiver add `webhook_configs` with a URL provided by the
destination. Restrict access to the file if it contains credentials and ensure
the Alertmanager container user can read it. Trigger a test alert and confirm
delivery with the receiver before relying on the route.

The starter rules cover missing exporters, writable filesystems with under 10%
available, and sustained CPU and GPU temperatures. Check that the CPU sensor on
each host reports a `Package id`, `Tdie`, or `Tctl` label, adjusting the selector
for other hardware. Tune temperature thresholds to each hardware model.
Guest filesystem usage does not report Proxmox thin-pool or ZFS capacity.
Monitor those separately. Hosting all three services together means an outage
of the monitoring machine stops both data collection and alerting.


## Validate the configuration

```sh
docker compose -f compose.central.yml config -q
docker compose -f compose.exporters.yml --profile gpu config -q
docker run --rm --entrypoint /bin/promtool -v "$PWD:/review:ro" -w /review \
  prom/prometheus:v3.5.0 test rules tests/infrastructure-alerts.yml
docker run --rm --entrypoint /bin/amtool -v "$PWD/alertmanager:/review:ro" \
  prom/alertmanager:v0.28.1 check-config /review/alertmanager.example.yml
```

## Add backup and Proxmox storage telemetry

On hosts running serverkeeper-willie, follow its Prometheus textfile instructions
and schedule the status collector, for example every 10 minutes. Set
`willie_status: enabled` on the corresponding Node Exporter target only after
configuring that job. Leave the label out on machines that do not run Willie.
The collector publishes LVM thin-pool data and metadata utilization, ZFS pool
capacity, per-VM backup age, and the most recent reported verification result.
The starter rules warn at 90% pool usage, when the daily backup is more than
48 hours old or absent from an observable status report, when opted-in status
telemetry is missing or older than 30 minutes, and on a reported verification
failure. Adjust these windows to match your backup schedule and service goals.
