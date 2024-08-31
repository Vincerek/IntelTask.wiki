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

**PVE 1**

interface gigabitEthernet 1/0/6
  switchport mode general
  switchport general allowed vlan 10,20 tagged
  description "PVE1"
![image](https://github.com/user-attachments/assets/13f8f4c3-58d3-4024-abcb-a6c4d313515b)


**PVE 2**

interface gigabitEthernet 1/0/7
  switchport mode general
  switchport general allowed vlan 10,20 tagged
  description "PVE2"
![image](https://github.com/user-attachments/assets/98c036ed-0ca0-428e-87ee-9c7caf1ea474)

**PVE 3**

interface gigabitEthernet 1/0/8
  switchport mode general
  switchport general allowed vlan 10,20,302 tagged
  description "PVE3"
![image](https://github.com/user-attachments/assets/e76dae23-3b4c-46bd-82ad-87c61b2bb675)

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
3. Create Database Server user, password and then database. Change `login` and `password`

```
sudo -i -u postgres psql -c "CREATE USER \"login\" WITH ENCRYPTED PASSWORD 'password'"
```
4. Create and configure the database for the user.

Create database, use your `login` and change `databasename` to your likings.

```
sudo -i -u postgres createdb -O "login" "databasename"
```
Now the database is successfuly created. You need to edit the configuration of the databse by using below command:

```
sudo vi /etc/postgresql/14/main/pg_hba.conf
```
add below lines at the end of the configuration in the existing configuration of the above file 

!!! USE YOUR'S `login` AND `databasename` !!!

```
host    databasename login 0/0     md5
```
![image](https://github.com/user-attachments/assets/f7324deb-9584-4663-bdfc-fdb53b2036ba)
Now exit the file and save it.
5. Initialize maas

Now it will get installed, once the maas is installed you need to initialize with the `databasename`, host `login` and password `password`.

```
sudo maas init region+rack --database-uri "postgres://login:password@localhost/databasename"
```

6. Setup admin credentials for maas

You will need to use below command to setup admin password;

```
sudo maas createadmin
```
Now you have to provide `Username`, `Password` and `Email`

7. Go to `http://localhost:5240/MAAS` and configure according to your network.

8. At `http://localhost:5240/MAAS` go to -> `admin`->`Import SSH key` and uploud your public SSH Key.
9. To deploy images on proxmox in the `OS` section select `Do not use any media` and then at `Network` select bridge you set when configurin maas.
10.After booting the machine you have to select it in Maas and configure power information and reboot it. When rebooting select the machine->`Take Action`->`Commission`
11.`Maas`->`Take Action`->`Deploy` and then reboot for the last time.
12. To access this machine use 

```
ssh ubuntu@<MACHINE IP>
```
!!! YOU CAN ONLY ACCESS THIS MACHINE FROM MACHINE YOU PROVIDED PUBLIC SSH KEY OR BY SSH -J !!!
