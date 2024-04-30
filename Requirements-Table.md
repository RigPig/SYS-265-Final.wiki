<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-cf554534-7fff-0623-9a28-0289835a04ae"><div dir="ltr" style="margin-left:0pt;" align="left">
Requirement | Description | Test
-- | -- | --
Num.1 | Redundant AD infrastructure using [DC1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Domain-Controller-01-and-ADDS-Configuration) + [DC2](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Domain-Controller-02-and-ADDS-Configuration). One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1. | [1](https://github.com/RigPig/SYS-265-Final/wiki/RMVT-Links#1)
Num.5 | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations wks01 wks02 represent your Active Directory Infrastructure. Your domain should be your groupname.local (final.local). Join all Windows systems to the domain and at least one of your Linux systems. | [5](https://github.com/RigPig/SYS-265-Final/wiki/RMVT-Links#5)
Num.2 | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be-redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. | [2](https://github.com/RigPig/SYS-265-Final/wiki/Deliverable-Screenshots#2-dhcp)
Num.3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. | [3](https://github.com/RigPig/SYS-265-Final/wiki/Deliverable-Screenshots#3-ansible-interactive)
Num.4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class to util, using an Ansible playbook. | [4](https://github.com/RigPig/SYS-265-Final/wiki/Deliverable-Screenshots#4-util-and-ansible-deploy)
Num.6 | Create an AD security group called linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub requirements). | [6](https://github.com/RigPig/SYS-265-Final/wiki/Deliverable-Screenshots#5-ad-infrastructure)
Num.7 | Install docker and a wiki/application of your choice on docker. | [7](https://github.com/RigPig/SYS-265-Final/wiki/Deliverable-Screenshots#7-docker-wiki)
Num.8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. | [8](https://github.com/RigPig/SYS-265-Final/wiki/Deliverable-Screenshots#9-create-a-domain-group-policy-that-allows-w1--w2-to-remote-desktop-between-one-another)
Num.9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. | [9](https://github.com/RigPig/SYS-265-Final/wiki/Deliverable-Screenshots#8-gpo-wallpaper)
Num.10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. | blank
Num.11 | Use Ansible to install an apt-package. | [11](https://github.com/RigPig/SYS-265-Final/wiki/Deliverable-Screenshots#11-apt)
Num.12 | Use Ansible to install a yum package. | [12](https://github.com/RigPig/SYS-265-Final/wiki/Deliverable-Screenshots#12-yum)
Num.13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password. | [13](https://github.com/RigPig/SYS-265-Final/wiki/Deliverable-Screenshots#13-linux-local)
Num.14 | Use Ansible to add a new Windows domain user. | [14](https://github.com/RigPig/SYS-265-Final/wiki/Deliverable-Screenshots#14-domain-user)

