# docker setup

## network config

```sudo nano /etc/netplan/00-installer-config.yaml```

and configure:

```dhcp4: false```

```addresses: 172.16.1.5/24```

```gateway4: 172.16.1.12```

```
nameservers:
search: ['final.local']
addresses: [10.0.5.2]
```

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/67c43a55-0bca-477e-9688-e89e9576211b)

apply the settings with ```sudo netplan apply```

now install network manager so we don't have to do this the clumsy way anymore:

```sudo apt install network-manager --fix-missing```

In the future, edit network settings with ```nmtui```

## Setting hostname

Run ```sudo hostnamectl set-hostname mgmt2-final```

```sudo nano /etc/hosts```

change "ubuntu" to "docker-final"

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/fbc1ff05-3324-4170-952f-6b016c8adefa)

```sudo nano /etc/cloud/cloud.cfg```

set ```preserve_hostname: true```

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/713812e7-2007-4b09-8135-572905902743)

reboot for good measure

## Installing and Configuring Docker

Run ```sudo apt update``` to update existing packages.

Install prerequisite packages: ````sudo apt install apt-transport-https ca-certificates curl software-properties-common```

Add GPG for Docker repository, run: ```curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg```

Add Docker repository to APY sources:

```
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Run ```sudo apt update``` again

Designate installation from Docker repository: ```apt-cache policy docker-ce```

Finally, we can install docker: ```sudo apt install docker-ce```

Make sure it is running with ```systemctl status docker```

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/a4274758-aa23-4405-81ab-981a7c62e803)

### Create a sudoer user for docker

```adduser dockeruser```

```usermod -aG sudo dockeruser```

Whitelisting dockeruser for docker:

```usermod -aG docker dockeruser```

```su dockeruser```

### Installing docker-compose

```
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

Now use this command to make it executable: ```sudo chmod +x /usr/local/bin/docker-compose```

run ```docker-compose --version``` to confirm installation

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/74cd68b8-7a2d-422d-803b-b0ea05aec6eb)

# Docker Application Deployment: Bookstack

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/c80906ae-4673-421f-bd8a-428e47ba23af)
