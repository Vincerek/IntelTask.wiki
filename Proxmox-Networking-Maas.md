# Proxmox/Networking/Maas
## Contents
1. [Proxmox Iso setup](#proxmox-iso-setup)
2. [Proxmox Installation (Graphical)](#proxmox-installation-graphical)
3. [Creating a Proxmox Cluster](#creating-a-proxmox-cluster)
4. [Networking Setup](#networking-setup)
5. [Ceph Cluster Setup](#ceph-cluster-setup)
5. [Maas](#maas)

### Proxmox ISO Setup

To prepare your Proxmox ISO installation:

1. Go to the Proxmox website and download the latest ISO Installer.
2. Use a third-party tool like Rufus, UltraISO, or YUMI to create a bootable USB drive.
3. Add the Proxmox ISO image file into the selected tool.
4. Insert a USB drive (this drive may be formatted) and burn the ISO file to it.
5. Once the ISO boot files are copied, insert the USB drive into the target computer to boot from the ISO.

### Proxmox Installation (Graphical)

To install Proxmox using the graphical interface:

1. Boot the target computer from the prepared USB drive.
2. Read and agree to the End User License Agreement (EULA).
3. Select the target hard disk for the installation and click 'Next'.
4. Choose your region and proceed by clicking 'Next'.
5. Set up the superuser password and provide an email address, then click 'Next'.
6. Configure the network settings as required and click 'Finish' to complete the installation.

### Creating a Proxmox Cluster

1. Access the Proxmox interface at the address set during installation.
2. Navigate to `Datacenter -> Cluster -> Create Cluster`.
3. Enter a name for the cluster and click 'Create'.
4. Copy the 'Join Information' provided for adding additional nodes.

For additional nodes (e.g., Pve2, Pve3):

1. Go to `Datacenter -> Cluster -> Join Cluster`.
2. Paste the 'Join Information' and click 'Join'.

### Networking Setup


To configure networking:

1. Set up VLANs as required for your network topology.

### Ceph Cluster Setup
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

### Maas

1. Installing maas on Ubuntu:

```
sudo snap install --channel=3.4 maas
```
Now maas is installed but you need to ensure to disable the timesynced service to avoid conflict with maas.
```
sudo systemctl disable --now systemd-timesyncd
```
2. Install and configure Postgres Database Server

```
sudo apt install -y postgresql
```
If the database is successfully install you will need to reboot the server

```
sudo reboot
```