# Ignition-8.3-on-Debian-13-VirtualBox---Complete-Installation-Guide
This repository documents the complete setup of an Ignition 8.3 Gateway on Debian 13 running in Oracle VirtualBox. It includes:
Objective

Deploy and configure Ignition 8.3 on Debian 13 running in VirtualBox and build an industrial automation training environment.

Environment
Item	Value
Host OS	Windows 11
Hypervisor	VirtualBox
Guest OS	Debian 13
Ignition Version	8.3.10
Architecture	64-bit
Network	NAT
Purpose	Learning / Development
Ignition-Debian13-Setup/
│
├── README.md
│
├── 01-VirtualBox-Setup/
│   ├── VM-Creation.md
│   ├── Resource-Sizing.md
│   ├── Networking.md
│   └── Shared-Folders.md
│
├── 02-Debian-Installation/
│   ├── Debian13-Installation.md
│   ├── User-Management.md
│   ├── Sudo-Configuration.md
│   └── Package-Updates.md
│
├── 03-Ignition-Installation/
│   ├── Ignition-Installer.md
│   ├── Java-Requirements.md
│   ├── Gateway-Configuration.md
│   └── License-Activation.md
│
├── 04-Ignition-Learning-Lab/
│   ├── OPC-UA-Simulator.md
│   ├── MQTT-Lab.md
│   ├── Historian-Lab.md
│   ├── Perspective-Lab.md
│   └── Vision-Lab.md
│
├── 05-Security/
│   ├── User-Roles.md
│   ├── Certificates.md
│   ├── Firewall.md
│   └── Backup-Recovery.md
│
├── 06-Industrial-Use-Cases/
│   ├── Tank-Farm.md
│   ├── Water-Treatment.md
│   ├── Filter-Dryer.md
│   ├── Utilities.md
│   └── MES-Integration.md
│
├── scripts/
│   ├── install_prereqs.sh
│   ├── backup_gateway.sh
│   └── ignition_healthcheck.sh
│
└── docs/
    ├── screenshots/
    ├── architecture/
    └── diagrams/
