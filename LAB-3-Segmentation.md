## LAB 3 Segmentation

<img width="647" height="620" alt="{3F777A8F-1D43-434F-929A-1AF1AAD7B98D}" src="https://github.com/user-attachments/assets/d41643be-d0d2-409f-8d7b-c8976ffde6f4" />

### Deliverable 8:

<img width="705" height="578" alt="Screenshot 2026-02-23 at 5 06 24 PM" src="https://github.com/user-attachments/assets/a2fc72ef-a807-4861-9328-affe55cb644b" />

## LAB STEPS & DELIVERABLES:

1.

#### *Configure wks01*

Cable `wks01` so that it is on LAN.

<img width="443" height="78" alt="{8BF56336-82C7-4E58-9683-80E9802DAC67}" src="https://github.com/user-attachments/assets/9e1fbca2-382f-4bfa-8e59-ffa305722d11" />

Once logged in change the IP to be the assigned IP.

<img width="296" height="211" alt="{E99C80B2-3982-49A2-930B-1BDBE9D81FE9}" src="https://github.com/user-attachments/assets/dfddba86-b6ad-476a-bac0-cce457e98795" />

Also change the hostname.

<img width="239" height="181" alt="{E03C6A77-E3CD-4FE9-9A99-4C47819A504C}" src="https://github.com/user-attachments/assets/c0dcdd1f-8a32-4ed3-96a7-598ebac6bf84" />

Then create a new user and add then to the Administrators group. After this you can reboot and login as the new user.

<img width="159" height="130" alt="{91D3D50A-08B1-4FF9-B827-DEF8626B206B}" src="https://github.com/user-attachments/assets/a7cc1e47-f008-48fa-a5b8-ddce961e7a7f" />

2.

#### *Update fw01 LAN Configuration*

Hop onto `fw01` and run these commands:

```
configure
set nat source rule 30 description "NAT FROM MGMT TO WAN"
set nat source rule 30 outbound-interface name eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade
commit
save
```

### Deliverable 1:

<img width="453" height="270" alt="{CB1E4187-D333-4CCF-9889-EA8F5B10B71B}" src="https://github.com/user-attachments/assets/4be5e190-8055-4305-8a10-5bd16d968cbd" />

### Deliverable 2:

<img width="705" height="451" alt="{A44289CB-6B57-4C6C-B5C8-4C86CA6441D6}" src="https://github.com/user-attachments/assets/3411354b-656e-4752-a1ed-e7e2dfda54cf" />

3.

#### *Configure fw-mgmt*

Add and configure both interfaces for `fw-mgmt`. One should be on LAN and the other on MGMT.

<img width="564" height="71" alt="{2C08A4B9-7250-4B17-B497-E651B7F2D9A8}" src="https://github.com/user-attachments/assets/17a04f05-8d88-4762-81cb-23d00e7642e9" />

Once on the `fw-mgmt` run these commands to change the hostname. Then reboot.

```
configure
set system host-name fw-mgmt-scott
commit
save
```

Next run these commands to add a description for each interface.

```
configure
set interfaces ethernet eth0 description SEC350-LANN
set interfaces ethernet eth1 description SEC350-MGMT
commit
save
```

Then run these commands to set the assigned address to each of the interfaces.

```
configure
set interfaces ethernet eth0 address 172.16.150.3/24
set interfaces ethernet eth1 address 172.16.200.2/28
commit
save
```

Now we need to set the gateway static route and dns server address like this.

```
configure
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set system name-server 172.16.150.2
commit
save
```

Then we need to set these rules for DNS forwarding.

```
configure
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system
commit
save
```

4.

#### *Configure mgmt02*

Make sure that `mgmt02` is cable to MGMT.

<img width="402" height="61" alt="Screenshot 2026-02-23 at 2 49 49 PM" src="https://github.com/user-attachments/assets/65e8a334-90ab-4a47-bf33-a1c40957a9a0" />

Once on `mgmt02` assign the IP, gateway, and DNS.

<img width="297" height="215" alt="Screenshot 2026-02-23 at 2 56 20 PM" src="https://github.com/user-attachments/assets/69e83827-b65f-4d1b-8182-784973baa5e5" />

Change the hostname but wait to reboot later.

<img width="318" height="138" alt="Screenshot 2026-02-23 at 2 57 42 PM" src="https://github.com/user-attachments/assets/9bc540ec-533a-49db-9cba-e51c0690178d" />

Then make a new user and add them to the administrators group. After that you can restart and log back in as the new user.

<img width="137" height="152" alt="Screenshot 2026-02-23 at 2 59 37 PM" src="https://github.com/user-attachments/assets/ca693cd5-0b47-419c-8804-a95c7908c6d7" />

5.

#### *RIP on FW1 and FW-MGMT* 

On `fw01` run these commands:

```
configure
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
commit
save
```

On `fw-mgmt` run these commands:

```
configure
set protocols rip interface eth0
set protocols rip network 172.16.200.0/29
commit
save
```

### Deliverable 3:

<img width="976" height="587" alt="Screenshot 2026-02-23 at 3 37 49 PM" src="https://github.com/user-attachments/assets/e47bff2b-eeac-4c1d-9bcb-9c6afade7983" />

6.

#### *Shutdown log01*

Power off the `log01` server as we will no longer need it.

7.

#### *Configure server Wazuh*

Cable `wazuh` to be on MGMT.

<img width="402" height="35" alt="Screenshot 2026-02-23 at 3 54 18 PM" src="https://github.com/user-attachments/assets/8fcadfd9-1a01-409a-a17e-4e633a835cc7" />

Create a new sudo user and change the hostname.

```
sudo adduser scott
sudo usermod -aG sudo scott
sudo hostnamectl set-hostname wazuh-scott
```

cd to `/etc/netplan` inside this directory will be a `.yaml` file called `50-cloud-init.yaml` this is the netplan config file. Assign you IP gateway, and DNS. then when your done run `sudo netplan apply`.

<img width="279" height="170" alt="Screenshot 2026-02-23 at 4 10 16 PM" src="https://github.com/user-attachments/assets/5bf37be5-3a0a-48c0-86aa-e9d8629d2dcf" />

### Deliverable 4:

<img width="562" height="311" alt="Screenshot 2026-02-23 at 4 13 34 PM" src="https://github.com/user-attachments/assets/46966627-b8e6-496a-ba54-56c2e2d7389a" />

8.

#### *Update client logging configurations*

Hop on to web01 and cd to `/etc/rsyslog.d` and run:

```
sudo rm sec350.conf
```

Then on `fw01` run this command:

```
configure
delete system syslog remote 172.16.50.5 facility authpriv level info
commit
save
```

### Deliverable 5:

SSH from `mgmt01` to `wazuh` and run a ping an tracepath.

<img width="661" height="359" alt="Screenshot 2026-02-23 at 4 34 30 PM" src="https://github.com/user-attachments/assets/8142dd76-5a3b-4bfe-bbb4-5e690ba4c70d" />

### Deliverable 6:

Ping from `web01` to wazuh.

<img width="418" height="128" alt="Screenshot 2026-02-23 at 4 36 18 PM" src="https://github.com/user-attachments/assets/13e89337-e7fb-4a52-96e0-19e216e42810" />

### Deliverable 7:

To get all of these commands you run these commands:

```
touch commands.txt
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" >> commands.txt
scp commands.txt scott@172.16.150.10:/home/scott
```

Then copy and paste it from chrome remote desktop into github.

Do this for both firewalls.


`fw01-scott`

```
set interfaces ethernet eth0 address '10.0.17.132/24'
set interfaces ethernet eth0 description 'SEC350-WAN'
set interfaces ethernet eth0 offload gro
set interfaces ethernet eth0 offload gso
set interfaces ethernet eth0 offload sg
set interfaces ethernet eth0 offload tso
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'SCOTT-DMZ'
set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'SCOTT-LAN'
set nat source rule 10 description 'NAT FROM DMZ to WAN'
set nat source rule 10 outbound-interface name 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'
set nat source rule 20 description 'NAT FROM LAN TO DMZ'
set nat source rule 20 outbound-interface name 'eth0'
set nat source rule 20 source address '172.16.150.0/24'
set nat source rule 20 translation address 'masquerade'
set nat source rule 30 description 'NAT FROM MGMT TO WAN'
set nat source rule 30 outbound-interface name 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'
set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding system
set system host-name 'fw01-scott'
set system name-server '10.0.17.2'
set system option reboot-on-upgrade-failure '5'
set system syslog local facility all level 'info'
set system syslog local facility local7 level 'debug'
set system syslog remote 172.16.50.5 facility authpriv
```

`fw-mgmt-scott`

```
set interfaces ethernet eth0 address '172.16.150.3/24'
set interfaces ethernet eth0 description 'SEC350-LAN'
set interfaces ethernet eth0 offload gro
set interfaces ethernet eth0 offload gso
set interfaces ethernet eth0 offload sg
set interfaces ethernet eth0 offload tso
set interfaces ethernet eth1 address '172.16.200.2/28'
set interfaces ethernet eth1 description 'SEC350-MGMT'
set protocols rip interface eth0
set protocols rip network '172.16.200.0/28'
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.200.2'
set service dns forwarding system
set system host-name 'fw-mgmt-scott'
set system name-server '172.16.150.2'
set system option reboot-on-upgrade-failure '5'
set system syslog local facility all level 'info'
set system syslog local facility local7 level 'debug'
```