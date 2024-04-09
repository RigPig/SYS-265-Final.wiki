w1 and w2 are Windows 11 workstations on the network

## Provisional Network Settings

Rclick this icon -> Open Network and Internet Settings -> Change Adapter Options -> Rclick Ethernet0 -> Properties

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/e5ec3dde-cd05-4f6a-829e-1ddc025e52ec)

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/81bd0bf9-4c4e-412b-9d48-c0b9acda0a75)

### Settings:

```IP Address:``` ```172.16.1.4``` (for w1) or ```172.16.1.5``` (for w2)

```Subnet Mask: 255.255.255.0```

```Default Gateway: 172.16.1.2```

```Preferred DNS Serer: 172.16.1.2```

OK and exit

### Testing

Try pinging gateway ```172.16.1.2```

and WAN ```google.com```

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/4345d334-103b-46b2-837c-6e56de67a0bc)

## Creating Local Admin

Open File Explorer, go to Local Disk (C:) -> Windows -> System32 -> lusrmgr.exe

Rclick users -> New User

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/a11d9d7b-3a46-4675-8fad-83fa4b086b60)

```User name: user-loc```

```Full name: user-loc```

```Description: Local Domain Account```

Set a secure password

### Adding it to admins

Users -> Rclick user-loc -> Properties

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/d320e2da-5327-4960-bdfa-d8167bd4a0df)

Member tab -> Add

Enter $hostname\Administrators, click OK

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/f44ef350-073b-461c-a71d-ee53fd3f7d22)
