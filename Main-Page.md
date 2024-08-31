### Home

**Welcome to my IntelTask wiki!**

This wiki provides comprehensive instructions on setting up and configuring a Proxmox cluster, including networking and Docker Swarm. Use the links below to navigate through the setup process:

- [Proxmox/Networking/Maas](Proxmox-Networking-Maas)
- [Docker Swarm/Portainer/Ansible](Docker-Portainer-Ansible)
- [Concept](#concept)

## Concept

Below setup allows you to create environment that is design to meet demands of modern software stacks

## Layer 1 (physical connectivity)
Physical connectivity diagram goes here
![LAYER1](https://github.com/user-attachments/assets/ea2d2669-7f54-4c77-a49e-e03e1ae722fa)

### PVE1
- CPU: 4 x Intel(R) Core(TM) i5-4590T CPU @ 2.00GHz (1 Socket)
- RAM: 16 GB
- DISK 1: 500 GB
- DISK 2: 256 GB
- DISK 3: 500 GB
### PVE2
- CPU: 4 x Intel(R) Core(TM) i5-4590T CPU @ 2.00GHz (1 Socket)
- RAM: 16 GB
- DISK 1: 512 GB
- DISK 2: 256 GB
- DISK 3: 500 GB
### PVE3
- CPU: 4 x Intel(R) Core(TM) i5-6400 CPU @ 2.70GHz (1 Socket)
- RAM: 32 GB
- DISK 1: 512 GB
- DISK 2: 1 TB



## Layer 2
Ethernet/vlan diagram goes here
![layer2 drawio](https://github.com/user-attachments/assets/b621e054-e34d-4ddc-9ce1-0973d1834999)



