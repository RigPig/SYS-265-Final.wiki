This will be done on all hosts except for W1, W2, and FW1

# CentOS 7

## Create deployer user

```useradd deployer```

```usermod -aG wheel deployer```

```passwd deployer```

### sudoers file

```nano /etc/sudoers.d/sys265```

add this line:

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/7edf3b3d-5df3-4220-81c3-2023feec4c00)

# Ubuntu

## Create deployer user

```useradd deployer```

```usermod -aG sudo deployer```

```passwd deployer```

### sudoers file

```nano /etc/sudoers.d/sys265```

add this line:

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/7edf3b3d-5df3-4220-81c3-2023feec4c00)


# Windows Server

Download the beta OpenSSH client using PowerShell

```Invoke-WebRequest -Uri "https://github.com/PowerShell/Win32-OpenSSH/releases/download/v9.5.0.0p1-Beta/OpenSSH-Win64.zip" -OutFile ".\Downloads\OpenSSH-Win64.zip"```

Alternatively, download it using a web browser if you have GUI

Once downloaded, take the following steps from https://www.saotn.org/install-openssh-in-windows-server/ to install it

```Unblock-File .\Downloads\OpenSSH-Win64.zip```

```cd C:\Windows\system32```

```Expand-Archive C:\Users\($username)\Downloads\OpenSSH-Win64.zip -DestinationPath .```

```Copy-Item -Recurse .\OpenSSH-Win64\ 'C:\'```

```&icacls C:\OpenSSH-Win64\libcrypto.dll /grant Everyone:RX```

```C:\OpenSSH-Win64\install-sshd.ps1```

```&sc.exe config sshd start= auto``` and ```&sc.exe config ssh-agent start= auto```

```&sc.exe start sshd``` and ```&sc.exe start ssh-agent```

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/00f357f1-25fc-4762-a946-cbed066f78d1)

Open Port 22: ```New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH Server' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22```

Run this command from [adamtheautomater.com/openssh-windows/](https://adamtheautomator.com/openssh-windows/) to set powershell as the default OpenSSH shell

```New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force```

On Server Core, you must use the ```sconfig``` command to turn on Remote Desktop (more secure clients only)

![image](https://github.com/RigPig/SYS-265-Final/assets/157998298/76ea1fb2-0af5-4459-b6af-9aa15675b880)

Try SSHing from MGMT2 via ```ssh($username)@final.local@($hostname)```

If it doesn't work, try restarting the VM