### 1. Redundant AD infrastructure

Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.

![321383635-49a7668b-99a4-4010-9b61-60c5f0ffd5e0](https://github.com/RigPig/SYS-265-Final/assets/157998298/2f545732-a83d-4505-a59d-38a3fe95942f)

![321383872-104dbc8f-45cc-48fe-a0c2-406a949feb01](https://github.com/RigPig/SYS-265-Final/assets/157998298/ed741d75-542c-47f2-93e1-ae5b9cd54f17)

https://github.com/RigPig/SYS-265-Final/assets/90580134/6c3bd9e8-c77a-4688-a29a-aa809c534be4

### 2. DHCP

DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.

https://github.com/RigPig/SYS-265-Final/assets/114109448/f5634421-7b9e-4b1e-9c39-b7bd7011a373


### 3. Ansible Interactive

MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/1e2a7443-6ecd-4e3d-87e3-df3a24abf26c)

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/9ec94bb3-4cd5-4f64-b137-8f004d06e9ea)

https://github.com/RigPig/SYS-265-Final/assets/90580134/3ba7d32c-18d5-4a67-a3b5-9e38f88e9764

### 4. Util and Ansible Deploy

Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class to util using an Ansible playbook.

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/92a6803f-532c-455d-bc97-48c47979e55e)

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/42defcd7-36e7-4138-b410-f8574fb2c693)

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/f6dc7bd0-bc2e-43ac-bc45-7dfae98c7197)


https://github.com/RigPig/SYS-265-Final/assets/90580134/9bced2b7-403f-434d-bb2c-5df416c21255

### 5. AD Infrastructure

MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure. Your domain should be your groupname.local. Join all windows systems to the domain and at least one of your Linux systems.

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/23ca3da5-0a60-477b-8627-7382da9f377f)

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/f216cab8-caec-4572-ba5a-b3109944c4fa)

### 6. Group Sudo

Create an AD security group called linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).

https://github.com/RigPig/SYS-265-Final/assets/90580134/b64dad97-c7c6-4569-9e3a-409be5785f6d

### 7. Docker Wiki

Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)

https://github.com/RigPig/SYS-265-Final/assets/157998298/fd496bf6-56eb-4efc-8887-7fc99f14f9a2

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/887dcb83-f764-40e9-94e6-d71861793685)

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/a919c032-486d-4b6b-9534-4f25d91ecf9d)

https://github.com/RigPig/SYS-265-Final/assets/90580134/f7044237-5188-4b04-ab79-8ef22474fdb5

### 8. GPO Wallpaper

Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.

https://github.com/RigPig/SYS-265-Final/assets/90580134/9136cb42-be92-4128-b90d-b5da272571d5

### 9. Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.

https://github.com/RigPig/SYS-265-Final/assets/90580134/cd4bf270-c23f-43b5-ba16-46b402eae2b1

### 10. Profiles and Shares on DFS

Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.

https://github.com/RigPig/SYS-265-Final/assets/90580134/3d47b6fd-9b87-42ff-9014-b0dede652905

### 11. apt

Use Ansible to install an apt-package.

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/d9d8eee1-af65-4d85-ba8c-3cc9a7529dd5)

https://github.com/RigPig/SYS-265-Final/assets/90580134/3593fc35-609b-46cb-bd6d-a51e6b1da27b


### 12. yum

Use Ansible to install a yum package.

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/ebcf2d47-8443-40df-a76e-29cae01741d9)

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/f427559c-f202-4598-b7de-1b21f51d43cc)

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/8d19d601-6aab-479e-bfdb-c8db4c29a796)


https://github.com/RigPig/SYS-265-Final/assets/90580134/04e26d48-1868-4883-a79c-324e03025472



### 13. Linux Local

Use Ansible to add a new Linux local user can be an SSH user or one with a password.

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/8441252f-0271-48db-8b0b-b0c02742e02e)

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/9d0075ac-1680-4671-88b0-5fe13c8b6798)

https://github.com/RigPig/SYS-265-Final/assets/90580134/e828c203-1cfa-4e22-b366-1bd94872f9de



### 14. Domain User

Use Ansible to add a new Windows domain user.

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/0b9d254f-71e3-4f0f-8a6e-b5d8d83b398e)

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/d72c9fe9-77fa-4ca2-8144-43b10f8b3a06)

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/5099b6bc-c8b7-4dd6-8acb-b7d4c5295a44)


https://github.com/RigPig/SYS-265-Final/assets/90580134/2ecd9fc8-a775-4657-9917-cf943b3ea235

