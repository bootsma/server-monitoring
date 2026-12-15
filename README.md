# Server  Monitoring
Author: Gregory J. Bootsma (and copilot)

Monitoring stack for GPU servers.

For multiple Proxmox hosts or VMs, see [central monitoring and exporter-only
installation](docs/CENTRAL_MONITORING.md). The commands below describe the
original single-host setup.

Components:
- Prometheus
- Grafana
- Node Exporter
- NVIDIA DCGM Exporter
- Custom Slurm Exporter

Dashboards:
- 1860 Node Exporter Full
- 12239 NVIDIA DCGM Exporter
- Slurm Dashboard

Requirements:
 - Docker
 - NVIDIA Container Toolkit

Requirement Install Scripts:

Docker (will remove your current system):

./clean_install_docker.sh

NVIDIA Container Toolkit:

./install_nvidia_container_toolkit.sh


Install After Clone:

cd server-monitoring
./init_directories.sh

For GPU and CPU monitoring:

docker compose -f docker-compose.yml up -d

For slurm:

docker compose -f docker-compose.yml -f docker-compose.slurm.yml build slurm-exporter

docker compose -f docker-compose.yml -f docker-compose.slurm.yml up -d



