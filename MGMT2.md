## Getting Connected

```sudo nano /etc/netplan/00-installer-config.yaml```

and configure:

```dhcp4: false```

```addresses: 172.16.1.16/24```

```gateway4: 172.16.1.12```

```
nameservers:
search: ['final.local']
addresses: [10.0.5.2]
```

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/3f3974ea-eca4-47f7-b321-fabd64e60bae)

apply the settings with ```sudo netplan apply```

now install network manager so we don't have to do this the clumsy way anymore:

```sudo apt install network-manager --fix-missing```

In the future, edit network settings with ```nmtui```

### Setting hostname

Run ```sudo hostnamectl set-hostname mgmt2-final```

```sudo nano /etc/hosts```

change "ubuntu" to "mgmt2-final"

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/6743fdfb-5f05-4d2a-b587-2f31742362d9)

```sudo nano /etc/cloud/cloud.cfg```

set ```preserve_hostname: true```

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/04c28efe-48bc-401f-903f-514fb63f82b4)

reboot for good measure

## Creating Users

make named sudoers "final" and "deployer"

```sudo adduser final```

```sudo adduser deployer```

```usermod -aG sudo final```

```usermod -aG sudo deployer```



## Adding DNS Records for Ansible

```nano /etc/hosts```

add host IPs to the file for ansible

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/1f87ec0e-82f8-43a0-89bb-5694e69bb9e1)


### Sudoers File

```nano /etc/sudoers.d/sys265```

Add this line

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/2db34fe7-3782-43f8-bee2-cd4cf3e5a47c)

## Installing Ansible

run ```sudo apt install ansible sshpass python3-paramiko```

## SSH Key

Generate an ssh key pair (default location, no password)

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/8b3ab0b4-d911-4e48-a67f-6bf51dd278c8)

### Moving key

use the command ```ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@($hostname)```

^ This step should be repeated with the hostname of every Linux ansible node. This will allow passwordless deployment on Linux hosts.

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/76558fbb-ef98-42f6-ac0e-7497a1dfe277)

test with ```ssh ($hostname)``` and ```sudo -i``` to test elevation to root

## Using Ansible

### Inventory File

This is where you will categorize hosts for sending ansible commands. For this project, ```cd ansible```, ```mkdir roles```, ```nano inventory.txt``` and add the following lines

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/6d10e568-142c-4409-b776-6baf3b1fe8cb)

we have categorized the hosts as [centos] and [windows] for issuing commands, a special [web] category for deployment of the webserver on util-final, and the [windows:vars] line is for specifying the use of powershell when accessing Windows hosts.

### Running commands on Linux Hosts

try the command ```ansible centos -a uptime -i inventory.txt```

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/274fd5c0-b868-48a2-b158-6eb0e32f9e0a)

As we can see, we can use this to get the uptime, load, and number of users for all Centos hosts. Pretty useful!

### Running commands on Windows Hosts

The formatting is a little different for running commands on Windows. For this reason, do not try to run the same command on Windows and Linux hosts. The win_shell cmdlet lets run whatever PowerShell command is in the quotations.

try the command ```ansible windows -i inventory.txt -m win_shell -a "whoami" -u Administrator@final.local --Ask-pass```

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/be993f02-8e54-42c4-9b5c-2ac45595dd96)

As we can see, ansible uses the administrator@final.local user on all Windows hosts.

### Application deployment to Linux hosts

We are going to get an Apache web server role from Ansible Galaxy and deploy it to util-final

```ansible-galaxy role install ggiinnoo.webserver```

Now let's write a playbook for it

```nano roles/webserver.yml``` with these contents

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/b0267395-8ced-4111-9544-a8b23ca92ad3)

This will start the webserver, open TCP ports 80 and 443, and restart the firewall.

Let's deploy it on util. Enter ```ansible-playbook -i inventory.txt roles/webserver.yml```

It will run this playbook, only on ansible nodes listed as "web".

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/719ee5ae-e746-4016-b3ba-c4499444424a)

Green is good

See if you can reach the webserver through a web browser on any GUI VM by navigating to http://util-final

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/9a71169e-72f6-47d4-be68-1294e982e648)
