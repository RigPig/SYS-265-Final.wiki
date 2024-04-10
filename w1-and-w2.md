w1 and w2 are Windows 11 workstations on the network

## Provisional Network Settings

Rclick this icon -> Open Network and Internet Settings -> Change Adapter Options -> Rclick Ethernet0 -> Properties -> IPV4 -> Properties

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

### Enabling ICMP

ICMP (for pinging) is disabled on Windows 11 by default. Go to control Panel->Network and Internet->Network and Sharing Center->Change Advanced Sharing Settings

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/86638562-0dc5-4a8e-91d5-e02bffc880cd)

Turn on file and printer sharing, save changes. This enables ICMP.

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/7a1c0c8a-bbaa-4edd-8305-587b0971b7fb)

## Joining to AD Domain

You can do this once the AD Domain and DNS is set up on DC1.

Change your DNS server away from the gateway's provisionary DNS to ```172.16.1.12```

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/2b6e95ec-4fa8-484b-8aaf-a92e794d50d6)

Now go to Control Panel -> System & Security -> System, click the first "Change Settings" Link

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/67706493-46ff-4e3c-ba8f-41c314f76155)

Click "Change"

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/db5c9404-a2b4-44db-ad47-93011725adf6)

Change the name to ```w1-final``` or ```w2-final```

Change the Domain to final.local

Click OK, and you should be able to connect.

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/9e18ce6d-f93a-4deb-8e8a-9ef15163e95a)

Don't forget to restart!