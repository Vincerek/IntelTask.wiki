# Docker/Portainer/Ansible
## Contents
1. [Docker Swarm](#to-set-up-a-docker-swarm)
2. [Portainer](#proxmox-installation-graphical)
3. [Ansible (SemaphoreUI)](#creating-a-proxmox-cluster)
4. [Ngix proxy manager](#networking-setup)
5. [Clear ml]()

### To set up a Docker Swarm:

1. Install Docker on your desired machines.
2. Create a Swarm by running `docker swarm init --advertise-addr <MANAGER-IP>`(MANAGER-IP in this example is the ip of PVE1) 
3. Add managers by running `docker swarm join-token manager` the output should look like this:

```
To add a manager to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-3fbxnymakld190brdt5j1vvq37lsigs1ihc0632xwbx1c735vy-7ehqn3p4b13iuzwx87khnx6cn 10.10.10.101:2377
```
Run the command produced by the `docker swarm join-token manager` output to "recruit" a manager.
4. Run the `docker node ls` command to view information about nodes and to check if they are in the Swarm
```
root@pve1:~# docker node ls
ID                            HOSTNAME   STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
41ldr8gujy10ea9r8h50ugyij *   pve1       Ready     Active         Reachable        27.1.2
4jc78jzw2c04t69c4lrozgont     pve2       Ready     Active         Leader           27.1.2
wph7mdj6lzwtaivcofxesbuxk     pve3       Ready     Active         Reachable        27.1.2
```

### Portainer
    
