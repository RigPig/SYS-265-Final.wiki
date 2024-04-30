# DHCP1 Config
* Use `nmtui` to get into the network settings and change the settings to be the same as the following screenshot
* ![image](https://github.com/RigPig/SYS-265-Final/assets/114109448/080cda37-8619-49ba-9e61-6dcbcb67bd92)

# DHCP2 Config
* Use `nmtui` to get into the network settings and change the settings to be the same as the following screenshot
* ![image](https://github.com/RigPig/SYS-265-Final/assets/114109448/2b1fab51-4e0f-4621-a035-27d8b1249570)

## DHCP1 Redundancy (primary)
1. `sudo yum install dhcp`
2. `sudo systemctl enable dhcp`
3. We need to edit the config file to use "failover peer" and to define our primary and secondary machines
4. Go to and edit **/etc/dhcp/dhcpd.conf**
```
failover peer “failover-dhcp” {
  primary;
  address 172.16.1.10:;
  port 847;
  peer address 172.16.1.11;
  peer port 647;
  max-response-delay 180;
  mclt 1800;
  split 128;
  load balance max seconds 3;
}
```
5. This second field of the config will be specifying what is normally put into the dhcp as far as settings and how we want it to run
```
subnet 172.16.1.0 netmask 255.255.255.0 {
        option routers 172.16.1.2;
        option subnet-mask 255.255.255.0;
        option domain-search "final.local";
        option domain-name-servers 172.16.1.12, 172.16.1.13;
        max-lease-time 12600;
        default-lease-time 3600;
        pool {
              failover peer "failover-dhcp":
              range 172.16.1.100 172.16.1.150;
        }
}
```
**_MAKE SURE TO USE_** `Systemctl restart dhcpd` **_after all is said and done_**

## DHCP2 Redundancy (secondary)
1. `sudo yum install dhcp`
2. `sudo systemctl enable dhcp`
3. We need to edit the config file to use "failover peer" and to define our primary and secondary machines (NOTE this will now be our secondary machine)
4. Go to and edit **/etc/dhcp/dhcpd.conf**
```
failover peer “failover-dhcp” {
  secondary;
  address 172.16.1.11;
  port 647;
  peer address 172.16.1.10;
  peer port 847;
  max-response-delay 180;
  mclt 1800;
  load balance max seconds 3;
}
```
5. This second field of the config will be specifying what is normally put into the dhcp as far as settings and how we want it to run
```
subnet 172.16.1.0 netmask 255.255.255.0 {
        option routers 172.16.1.2;
        option subnet-mask 255.255.255.0;
        option domain-search "final.local";
        option domain-name-servers 172.16.1.12, 172.16.1.13;
        max-lease-time 12600;
        default-lease-time 3600;
        pool {
              failover peer "failover-dhcp":
              range 172.16.1.100 172.16.1.150;
        }
}
```
**_MAKE SURE TO USE_** `Systemctl restart dhcpd` **_after all is said and done_**