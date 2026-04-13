## Midterm Assessment

<img width="608" height="507" alt="Screenshot 2026-03-16 at 10 05 24 AM" src="https://github.com/user-attachments/assets/775da8e8-5887-43d2-9e80-4feada7ca568" />

## LAB STEPS & DELIVERABLES:

1.

#### *edge01 - Network Configuration*

Make sure there are network adapters for WAN, LAN, and DMZ.

<img width="611" height="148" alt="Screenshot 2026-03-16 at 10 13 07 AM" src="https://github.com/user-attachments/assets/31e69714-6cc2-48a9-96fe-3122667e7118" />

#### *edge01 routing requirements*

Set a new hostname:

<img width="672" height="246" alt="Screenshot 2026-03-22 at 1 49 47 PM" src="https://github.com/user-attachments/assets/b854de42-3f0e-41ff-8df3-b8d129caf85e" />

Now set the IP's and Masks for each interface following this command:

```
set interfaces ethernet ethX address IPADDRESS/MASK
```

It should look like this:

<img width="1059" height="292" alt="Screenshot 2026-03-22 at 3 15 08 PM" src="https://github.com/user-attachments/assets/64650588-0e62-4096-b379-326252e1a082" />

Set the default gateway:

```
configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
```

<img width="1097" height="262" alt="image" src="https://github.com/user-attachments/assets/d58c368f-481c-400d-aaa4-8fe82590ac9d" />

Next run these commands to allow dns for DMZ and LAN:

```
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
set service dns forwarding system
commit
save
```

Next we need to set NAT rules:

```
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade

set nat source rule 20 description "NAT FROM LAN TO DMZ"
set nat source rule 20 outbound-interface name eth0
set nat source rule 20 source address 172.16.150.0/24
set nat source rule 20 translation address masquerade

set nat source rule 30 description "NAT FROM MGMT TO WAN"
set nat source rule 30 outbound-interface name eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade
commit
save
```

On `edge01` run these RIP commands for DMZ:

```
configure
set protocols rip interface eth1
set protocols rip network 172.16.50.0/29
commit
save
```

After this I rebooted `fw-mgmt`

2.

#### *nginx*

Make sure that `nginx` is cabled to DMZ.

<img width="488" height="235" alt="Screenshot 2026-03-22 at 3 20 49 PM" src="https://github.com/user-attachments/assets/4d08c4a0-50b4-4547-9bb1-b3ead27b0ab1" />

Once logged in run these commands:

```
sudo adduser scott
sudo usermod -aG sudo scott
sudo hostnamectl set-hostname wazuh-scott
```

Next edit the `yaml` file in `/etc/netplan` then run `sudo netplan apply`:

<img width="345" height="230" alt="Screenshot 2026-03-22 at 3 36 38 PM" src="https://github.com/user-attachments/assets/ff60d261-b913-49d7-8e07-8108e1a283d2" />

Next we need to install *nginx* on the server.

```
sudo apt get update
sudo apt get upgrade
sudo apt install nginx
```

Next you need to change the default landing page (`/var/www/html`) to a custom html page with the hostname displayed.

<img width="425" height="224" alt="Screenshot 2026-03-22 at 3 55 34 PM" src="https://github.com/user-attachments/assets/41ee8ff2-bbb5-4b7a-b330-717430d9cc88" />

### Deliverable 1:

<img width="555" height="219" alt="Screenshot 2026-03-22 at 3 54 04 PM" src="https://github.com/user-attachments/assets/b16bf5f8-3f81-4338-a527-7e2c9f54b722" />

3.

#### *Traveler*

Make sure that it is cabled to the WAN.

<img width="488" height="114" alt="Screenshot 2026-03-22 at 4 02 45 PM" src="https://github.com/user-attachments/assets/4ed52e4d-83f2-4dc3-85c2-ffa6ba1e8ff7" />

Set networking attributes:

<img width="421" height="467" alt="Screenshot 2026-03-22 at 4 06 31 PM" src="https://github.com/user-attachments/assets/6643567a-8f8d-49f2-9c8a-09c8dbdde6ff" />

Change the hostname:

<img width="382" height="185" alt="Screenshot 2026-03-22 at 4 07 37 PM" src="https://github.com/user-attachments/assets/0b001104-8fca-46cf-984b-0ab73b11115a" />

Then create a new named administrator.

<img width="203" height="180" alt="Screenshot 2026-03-22 at 4 10 07 PM" src="https://github.com/user-attachments/assets/def221b0-d83b-4ce5-9c42-b7533b85b32f" />

4.

#### *edge01 port forwarding*

Run these commands:

```
configure
set nat destination rule 10 description "HTTP to NGINX"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
commit
save
```

Heres what it should look like:

<img width="706" height="486" alt="Screenshot 2026-03-22 at 4 30 47 PM" src="https://github.com/user-attachments/assets/247c7a12-e009-4f3b-a6a2-935084cb1b57" />

Back on `traveler`:

### Deliverable 2:

<img width="793" height="539" alt="Screenshot 2026-03-22 at 4 33 32 PM" src="https://github.com/user-attachments/assets/2a2ac887-85c7-42a0-a903-ae73b46a84d7" />

5.

#### *nginx wazuh agent*

Having problems with wazuh agent not appearing:

```
configure
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eth0
set firewall zone DMZ member interface eth1
set firewall zone LAN member interface eth2
commit
save
```

```
configure
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name WAN-to-DMZ default-log 
set firewall ipv4 name DMZ-to-WAN default-log
set firewall zone WAN from DMZ firewall name DMZ-to-WAN 
set firewall zone DMZ from WAN firewall name WAN-to-DMZ 
commit
save
```

```
configure
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.0/29
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80,22
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"
set firewall ipv4 name WAN-to-DMZ rule 1 action accept
set firewall ipv4 name WAN-to-DMZ rule 1 state established
commit
save
```

```
configure
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 state established
commit
save
```

```
configure
set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name LAN-to-DMZ default-log
set firewall ipv4 name DMZ-to-LAN default-log
set firewall zone LAN from DMZ firewall name DMZ-to-LAN
set firewall zone DMZ from LAN firewall name LAN-to-DMZ
commit
save
```

```
configure
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall ipv4 name DMZ-to-LAN rule 10 description "Wazuh agent comms with Wazuh server"
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 1 action accept
set firewall ipv4 name LAN-to-DMZ rule 1 state established
commit
save
```

```
configure
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log
set firewall ipv4 name LAN-to-WAN rule 1 action accept
set firewall zone WAN from LAN firewall name LAN-to-WAN
commit
save
```

```
configure
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN default-log
set firewall ipv4 name WAN-to-LAN rule 10 state established
set firewall ipv4 name WAN-to-LAN rule 10 action accept
set firewall ipv4 name WAN-to-LAN rule 10 state related
set firewall zone LAN from WAN firewall name WAN-to-LAN
commit
save
```

```
configure

set firewall ipv4 name LAN-to-DMZ rule 10 action accept
set firewall ipv4 name LAN-to-DMZ rule 10 source address 172.16.150.0/24
set firewall ipv4 name LAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 10 destination port 80,443

set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.0/29
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp

set firewall ipv4 name DMZ-to-LAN rule 1 action accept
set firewall ipv4 name DMZ-to-LAN rule 1 state established
set firewall ipv4 name DMZ-to-LAN rule 1 state related

commit
save
```

### Deliverable 3:

<img width="1061" height="514" alt="Screenshot 2026-04-13 at 3 08 44 AM" src="https://github.com/user-attachments/assets/5968f036-589b-4a21-81b8-089e23a4ec74" />

### Deliverable 4:

<img width="633" height="766" alt="Screenshot 2026-04-12 at 11 19 32 PM" src="https://github.com/user-attachments/assets/beaa3477-a100-439d-94b6-4b464ef3ef06" />

### Deliverable 5:

<img width="633" height="766" alt="Screenshot 2026-04-12 at 11 19 32 PM" src="https://github.com/user-attachments/assets/10357135-7fb9-4937-ab0d-dd209c05219a" />

<img width="931" height="397" alt="Screenshot 2026-04-12 at 11 23 21 PM" src="https://github.com/user-attachments/assets/6db33e88-bfdf-4881-97e8-367a106b9b17" />

#### *dhcp*

Make sure the dhcp box is on the LAN then set up the box like usual.

Netplan for dhcp server:

<img width="315" height="168" alt="Screenshot 2026-04-12 at 11 49 55 PM" src="https://github.com/user-attachments/assets/6648cef0-2613-4574-8334-b71be757d04a" />

Now we can install dhcp with command:

```
sudo apt install isc-dhcp-server -y
```
Next `cd /etc/default` then `sudo vi isc-dhcp-server` add the interface.

<img width="144" height="51" alt="Screenshot 2026-04-12 at 11 56 00 PM" src="https://github.com/user-attachments/assets/b59838f0-b5c7-4d68-bcfd-3331f8d6f225" />

Then do `sudo vi /etc/dhcp/dhcpd.conf`

<img width="311" height="374" alt="Screenshot 2026-04-13 at 12 09 09 AM" src="https://github.com/user-attachments/assets/5ad8bfb5-8bdb-488d-a6c9-985ae575764e" />

Then make sure to run these commands:

```
sudo systemctl start isc-dhcp-server
sudo systemctl enable isc-dhcp-server
sudo systemctl stauts isc-dhcp-server
```

Then on `wks01` run:

```
ipconfig /release
ipconfig /renew
ipconfig /all
```

### Deliverable 6:

<img width="442" height="294" alt="Screenshot 2026-04-13 at 12 17 16 AM" src="https://github.com/user-attachments/assets/e90eb64e-77ab-4da2-ab2c-ae455f2c5a97" />

### Deliverable 7:

<img width="1146" height="526" alt="Screenshot 2026-04-13 at 3 17 14 AM" src="https://github.com/user-attachments/assets/cb79ae0e-0133-492a-a5e2-e1aec31091c6" />

### Deliverable 8:

Couldn't get it to work with `traveler`, but works with `mgmt01`.

<img width="701" height="680" alt="Screenshot 2026-04-13 at 5 16 44 AM" src="https://github.com/user-attachments/assets/be240172-5ad0-44ac-9d3d-244b4af3c25d" />

### Deliverable 9:

<img width="363" height="330" alt="Screenshot 2026-04-13 at 2 02 29 AM" src="https://github.com/user-attachments/assets/3a996402-d378-4ee3-baf8-1e0a1e62149d" />

