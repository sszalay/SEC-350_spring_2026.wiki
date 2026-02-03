## LAB 1.1 Routing and DMZ

<img width="583" height="533" alt="Screenshot 2026-01-26 at 2 32 11 PM" src="https://github.com/user-attachments/assets/5dce6b6c-2eda-4654-8a39-4485adb89f29" />

### Deliverable 11:

<img width="884" height="655" alt="Screenshot 2026-02-03 at 12 15 02 PM" src="https://github.com/user-attachments/assets/6ace3c85-b51c-4268-b99d-2822bd460e17" />

## LAB STEPS & DELIVERABLES:

#### *Configuring rw01-scott*

1.

First check the network device for rw01 and make sure it is connected to the WAN.

<img width="370" height="125" alt="Screenshot 2026-01-26 at 2 51 56 PM" src="https://github.com/user-attachments/assets/62c61c61-99c1-4762-836b-57811546ab28" />

2.

Next we need a new sudo user and to change the hostname. Run these commands:

```
sudo adduser scott
sudo usermod -aG sudo scott
sudo hostnamectl set-hostname rw01-scott
```

<img width="371" height="267" alt="Screenshot 2026-01-26 at 3 04 05 PM" src="https://github.com/user-attachments/assets/6c724c86-4f7d-4647-998c-82ffc949fecb" />

3.

Next we need to set our assigned static IP for rw01. You can run the command `nmtui` to edit this.

<img width="327" height="177" alt="Screenshot 2026-01-26 at 3 15 15 PM" src="https://github.com/user-attachments/assets/2c208fc6-31c1-442a-99cd-29678f8a2b90" />

You can test to make sure it is set up with `ip a`. Now is also a good point to reboot and log back into the new user you just made.

<img width="441" height="205" alt="Screenshot 2026-01-26 at 3 11 03 PM" src="https://github.com/user-attachments/assets/5760ceb5-01c5-437d-9028-7e1e579d1bc2" />

4.

### Deliverable 1:

For the first deliverable open the web browser and navigate to `champlain.edu`. If everything has been done right you should connect correctly.

<img width="868" height="361" alt="Screenshot 2026-01-26 at 3 17 34 PM" src="https://github.com/user-attachments/assets/c4d15b08-27f8-4535-af0c-20b527867ba4" />

***

#### *Configuring basic routing on fw01*

5.

First edit the hardware and add the two missing network devices. You should have WAN,DMZ, and LAN.

<img width="549" height="89" alt="Screenshot 2026-01-26 at 4 08 49 PM" src="https://github.com/user-attachments/assets/84d76a1c-7eca-4344-a1ec-7074e1a266e3" />

6.

Next we are going to set the hostname on fw01.

```
configure
set system host-name fw01-scott
commit
save
exit
```

<img width="629" height="290" alt="Screenshot 2026-01-26 at 4 17 11 PM" src="https://github.com/user-attachments/assets/4f34fcb8-36ad-4f43-9809-3e7db2bf3fc6" />

Then run `exit` again and log back in so you have the new hostname.

7.

Next we need to set descriptions for each of the interfaces.

```
configure
set interfaces ethernet eth0 description SEC350-WAN
commit
save
exit
```

It should look like this when your done.

<img width="976" height="244" alt="{3999177B-40C6-4A88-ADF5-3AD9BB0DCCFD}" src="https://github.com/user-attachments/assets/101fa24a-a750-4032-b406-bf09ebd6509e" />

8.

Now we need to assign IP's for each of the interfaces. Run this command for each of the interfaces.

```
set interfaces ethernet ethX address IPADDRESS/MASK
```

<img width="1212" height="310" alt="{036DB7EB-EBD8-43C0-9916-E7772E40A00C}" src="https://github.com/user-attachments/assets/74486274-bea3-4269-9fa8-488609210d36" />

9.

Now we need to set the default gateway and the DNS.

```
configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
```

<img width="1097" height="262" alt="{D4E33E78-D76E-45EE-814D-9AC2D3B7D75A}" src="https://github.com/user-attachments/assets/abe450c2-0ca8-4d4b-b967-78f7144d5537" />

10.

### Deliverable 2:

Screenshot showing a successful ping to google.com.

<img width="1215" height="273" alt="{5B2D04D7-2F32-4BC8-A789-AF3CE3955070}" src="https://github.com/user-attachments/assets/570be6d5-23f2-47c5-9e5f-83bb69ec59d3" />

11.

#### *Configuring web01*

First configure the network device so that `web01` is on the DMZ.

<img width="534" height="264" alt="{61AFCBD6-18F1-4627-9593-FBB47D32EACE}" src="https://github.com/user-attachments/assets/db12b07f-731c-4072-9ea3-c1557127c91e" />

12.

Once on `web01` we need to create a new user, add them to wheel, change the new users password, and set a new hostname.

```
sudo adduser scott
sudo usermod -aG wheel scott
sudo passwd scott
sudo hostnamectl set-hostname web01-scott
```

You can run `exit` when your done and log back in as the new user.

13.

Next we need to change the IP address and other networking settings. You can run `sudo nmtui` and edit the connection like this.

<img width="449" height="101" alt="{0D8755B2-C542-47EC-A083-0BF41CBFFBEA}" src="https://github.com/user-attachments/assets/7bc0c31d-d1a0-4a9e-b0db-1e75e9e16f20" />

*If you cannot ping the DMZ interface on fw01 then check nmtui and the fw01 interfaces to make sure everything was setup right.*

14.

#### *Configuring fw01 for NAT and DNS Forwarding on fw01*

Go back on `fw01` and run these commands.

```
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```

15.

### Deliverable 3:

Successful ping to `8.8.8.8` but failed for `google.com`

<img width="521" height="224" alt="{1B0DDD0C-9DBA-4A77-A238-471B65915C62}" src="https://github.com/user-attachments/assets/312f3e68-7467-4fb6-a649-1b539159de64" />

16.

#### *Configuring fw01 for DNS forwarding*

Back on `fw01` run these commands.

```
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save
```

17.

### Deliverable 4:

Successful ping to `google.com`.

<img width="702" height="144" alt="{48F117A6-A674-465A-94AA-1063A7FF2749}" src="https://github.com/user-attachments/assets/13009b24-1981-4b64-b166-87fd23f83748" />

18.

#### *Configuring log01*

First make sure that `log01` is on DMZ.

<img width="533" height="282" alt="{54E13F9D-3405-49E2-A361-90EEFB7692AA}" src="https://github.com/user-attachments/assets/a2c9d430-ab96-4e64-8523-40e33a67a342" />

19.

Same as `web01` we need to setup the server the same way.

```
sudo adduser scott
sudo usermod -aG wheel scott
sudo passwd scott
sudo hostnamectl set-hostname log01-scott
```

20.

And set the assigned IP address, DNS, and default gateway.

<img width="413" height="126" alt="{31F80729-9F40-415A-BD4B-6F80EDEFEFA0}" src="https://github.com/user-attachments/assets/b0ceb193-4e70-4741-836c-1afc81603eef" />

21.

### Deliverable 5:

<img width="820" height="372" alt="{5BFD741C-99D2-469D-A2E4-38F1E280D931}" src="https://github.com/user-attachments/assets/4f27b98b-5d89-4166-b7f8-1d5396b0e883" />

22.

#### *Configuring httpd on web01*

To install httpd run this command:

```
sudo yum install httpd -y
```

Then run these commands when it is installed.

```
sudo systemctl enable httpd
sudo systemctl start httpd
```

23.

#### *Configuring firewall on web01*

To edit firewall rules on `web01` you need to use `firewall-cmd` aka `firewalld`. Here are the commands I ran.

```
sudo firewall-cmd --add-port=80/tcp --permanent
sudo firewall-cmd --add-port=443/tcp --permanent
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --add-service=https --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

24.

#### *Testing httpd on web01 from rw01*

On `rw01` go to the top right to edit connection. Then click on the IPv4 tab, and make a new route like this.

<img width="271" height="111" alt="{76FCA5A3-1CD9-445E-8F89-46F11C9B70D9}" src="https://github.com/user-attachments/assets/329b0d66-48d1-4042-8b50-df26975b2671" />

*Make sure to press ok and save!*

25.

### Deliverable 6:

*If you can't connect to this make sure your reloaded firewall-cmd after adding the ports and services.*

<img width="660" height="257" alt="{3A583273-35CE-4F33-AE37-6C9ED9B4E495}" src="https://github.com/user-attachments/assets/b5803831-9619-41db-a302-11211a129574" />

26.

#### *Configuring rsyslog services on log01*

On `log01` I ran these commands:

```
sudo firewall-cmd --add-port=514/tcp --permanent
sudo firewall-cmd --add-port=514/udp --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

27.

Still on `log01`. Open `/etc/rsyslog.conf` and uncomment these two sections.

<img width="505" height="186" alt="Screenshot 2026-02-03 at 11 49 30 AM" src="https://github.com/user-attachments/assets/1ae305dc-eb8e-4a6f-9682-46f8a1a79b62" />

28.

#### *Configuring rsyslog client on web01*

Now go on `web01` and create the file: `/etc/rsyslog.d/sec350` with this inside:

```
user.notice @172.16.50.5
```

Save and close, then restart rsyslog on `web01`.

29.

#### *Test rsyslog messaging from web01 to log01*

Go on `log01` go to `/var/log` and run this command.

```
tail -f messages
```

Then go on `web01` an run this:

```
sudo systemctl restart rsyslog
logger -t test TESTFROMWEB01TOLOG01
```

30.

### Deliverable 7:

Go back to `log01` and screenshot this.

<img width="748" height="221" alt="Screenshot 2026-02-03 at 11 56 42 AM" src="https://github.com/user-attachments/assets/d55c954a-8073-4841-bbeb-d3acc9cf2bd1" />

31.

### Deliverable 8:

Then go onto `rw01` and follow this ssh path: `rw01 > web01 > log01`. Then take a screenshot.

<img width="593" height="264" alt="Screenshot 2026-02-03 at 11 59 07 AM" src="https://github.com/user-attachments/assets/15779b0e-cd83-455b-9499-757eeb121b63" />

