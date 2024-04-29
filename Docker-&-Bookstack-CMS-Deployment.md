# Docker-Final Setup

## Network Config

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

We will be using Docker to deploy BookStack, a free, open-source wiki server. It will function as a Wiki accessible via web browser on W1, W2, and MGMT1.
On docker-final...

```cd /home/dockeruser```

make a directory for bookstack

```mkdir bookstack```

make a compose file:

```nano docker-compose.yml```

paste the following text:

```
---
version: "2"
services:
  bookstack:
    image: lscr.io/linuxserver/bookstack
    container_name: bookstack
    environment:
      - PUID=1000
      - PGID=1000
      - APP_URL=http://docker-final:6875
      - DB_HOST=bookstack_db
      - DB_PORT=3306
      - DB_USER=bookstack
      - DB_PASSWORD=($password)
      - DB_DATABASE=bookstackapp
    volumes:
      - /home/dockeruser/bookstack/bookstack_config
    ports:
      - 6875:80
    restart: unless-stopped
    depends_on:
      - bookstack_db
  bookstack_db:
    image: lscr.io/linuxserver/mariadb
    container_name: bookstack_db
    environment:
      - PUID=1000
      - PGID=1000
      - MYSQL_ROOT_PASSWORD=($password)
      - TZ=America/New_York
      - MYSQL_DATABASE=bookstackapp
      - MYSQL_USER=bookstack
      - MYSQL_PASSWORD=($password)
    volumes:
      - /home/dockeruser/bookstack/bookstack_db_config
    restart: unless-stopped
```

save + quit

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/1b111c45-7365-40ce-8f31-c29e8043f94a)

Now run the playbook with ```sudo docker-compose up -d```

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/c80906ae-4673-421f-bd8a-428e47ba23af)

It should be running now!

## Using BookStack

On any Windows GUI machine, use a web browser to navigate to ```http://docker-final:6875```

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/abad7c62-9346-4ced-bf13-bfc5f7c51013)

If you can reach a page like this, it was installed correctly.

default email: ```admin@admin.com```

default Password: ```password```

You should definitely go to Settings->Users->Admin to change the admin password to something secure
![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/1ad86052-e7f6-444f-b751-5cf708fccb20)

### Creating a Book

In BookStack, a Book is like a Folder

Go to Books->Create New Book

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/28bcf1fa-affe-4df6-9b07-3017268b31b4)

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/4fca4e71-2811-4476-927e-f52641b23702)

On the book, you can create a new Page. A Page is equivalent to a Wiki Page. You can also create a Chapter, which is like a subfolder within a book.

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/985cf839-7339-4669-8442-f835d3325a4e)

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/d9d29bb6-f1ed-498b-abf3-960f80c1cb09)


### Troubleshooting:

If you modify compose.yml, you should run ```docker-compose down && docker-compose rm``` before running it again, to fully kill off the old instance.

If the Log In page's CSS won't load, the issue probably has to do with the APP_URL line of your compose file.

### Credits

Compose File based on linuxserver.io's https://github.com/linuxserver/docker-bookstack
Special thanks to Techdox's Setup Tutorial on Youtube https://www.youtube.com/watch?v=VQj5kg7orAM