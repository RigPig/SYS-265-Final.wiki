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