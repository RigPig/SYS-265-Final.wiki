# On dc1-final
* start with using `sconfig` 
* looking at the options use the following prompts to access network settings and then the following information should look like this:
 
![image](https://github.com/RigPig/SYS-265-Final/assets/114109448/19f1a90e-aaa3-4f58-83e6-9eb57ddc7b7b)

# On dc2-final
* start with using `sconfig`
* looking at the options use the following prompts to access network settings and then the following information should look like this:

![image](https://github.com/RigPig/SYS-265-Final/assets/114109448/fc6da0b2-39f2-4043-b7c4-03cb3f599a60)

# Creating the Domain
* On dc1-final follow these commands:
    - `powershell`
    - `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
    - `Install-ADDSForest -DomainName final.local`
    - **Don't forget to restart VM!!**

# Redundant ADDS
* On dc2-final follow these commands:
    - `powershell`
    - `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
    - `Install-ADDSDomainController -InstallDns -Credential (Get-Credential <DomainName\Administrator>) -DomainName <DomainName> -SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "<Administrator Password>" -Force)`
    - The <DomainName> and Password should be replaced with your domain name and your password for the Administrator Account on dc2
    - **Don't forget to restart VM!!**