### Home

**Welcome to my IntelTask wiki!**

This wiki provides comprehensive instructions on setting up and configuring a Proxmox cluster, including networking and Docker Swarm. Use the links below to navigate through the setup process:

- [Proxmox/Networking/Maas](Proxmox-Networking-Maas)
- [Docker Swarm/Portainer/Ansible](Docker-Portainer-Ansible)


### Concept

Below setup allows you to create environment that is design to meet demands of modern software stacks


## Layer 1 (physical connectivity)
Physical connectivity diagram goes here

## Layer 2
Ethernet/vlan diagram goes here
## Layer 3
IP addressing diagram goes here


### Proxmox ISO Setup

**Proxmox ISO Setup**

To prepare your Proxmox ISO installation:

1. Go to the Proxmox website and download the latest ISO Installer.
2. Use a third-party tool like Rufus, UltraISO, or YUMI to create a bootable USB drive.
3. Add the Proxmox ISO image file into the selected tool.
4. Insert a USB drive (this drive may be formatted) and burn the ISO file to it.
5. Once the ISO boot files are copied, insert the USB drive into the target computer to boot from the ISO.

### Proxmox Installation

**Proxmox Installation (Graphical)**

To install Proxmox using the graphical interface:

1. Boot the target computer from the prepared USB drive.
2. Read and agree to the End User License Agreement (EULA).
3. Select the target hard disk for the installation and click 'Next'.
4. Choose your region and proceed by clicking 'Next'.
5. Set up the superuser password and provide an email address, then click 'Next'.
6. Configure the network settings as required and click 'Finish' to complete the installation.

### Creating a Proxmox Cluster

**Creating a Proxmox Cluster**

1. Access the Proxmox interface at the address set during installation.
2. Navigate to `Datacenter -> Cluster -> Create Cluster`.
3. Enter a name for the cluster and click 'Create'.
4. Copy the 'Join Information' provided for adding additional nodes.

For additional nodes (e.g., Pve2, Pve3):

1. Go to `Datacenter -> Cluster -> Join Cluster`.
2. Paste the 'Join Information' and click 'Join'.

### Networking Setup

**Networking Setup**

To configure networking:

1. Set up VLANs as required for your network topology.

### Ceph Cluster Setup

**Ceph Cluster Setup**

To create a Ceph cluster:

1. On each Proxmox node (Pve1, Pve2, Pve3), go to `Ceph -> Install Ceph`.
2. Choose 'Repository No-Subscription' and click 'Start'.
3. Configure Ceph settings and proceed with the installation.

To set up OSDs:

1. On each node (Pve1, Pve2, Pve3), go to `OSD -> Create OSD`.
2. Select the desired disk and click 'Create'.

To create a Pool:

1. On Pve1, navigate to `Pools -> Create`.
2. Enter a name and create the pool.

To add monitors:

1. On Pve2 and Pve3, go to `Monitor -> Create`.

### Docker Swarm Setup

