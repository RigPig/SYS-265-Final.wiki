This will be done on all hosts except for W1, W2, and FW1

# Centos 7

## Create deployer user

```useradd deployer```

```usermod -aG wheel deployer```

### sudoers file

```nano /etc/sudoers.d/sys265```

add this line:

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/7edf3b3d-5df3-4220-81c3-2023feec4c00)

# Ubuntu

## Create deployer user

```useradd deployer```

```usermod -aG sudo deployer```

### sudoers file

```nano /etc/sudoers.d/sys265```

add this line:

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/7edf3b3d-5df3-4220-81c3-2023feec4c00)

# Windows Server

Download the beta OpenSSH client using PowerShell

```Invoke-WebRequest -Uri "https://github.com/PowerShell/Win32-OpenSSH/releases/download/v9.5.0.0p1-Beta/OpenSSH-Win64.zip" -OutFile ".\Downloads\OpenSSH-Win64.zip"```

Once downloaded, take the following steps from https://www.saotn.org/install-openssh-in-windows-server/ to install it

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/00f357f1-25fc-4762-a946-cbed066f78d1)

Open Port 22: ```New-NetFirewallFule -Name sshd -DisplayName 'OpenSSH Server' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22'''