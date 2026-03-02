## LAB 4.2 Network Firewalls

<img width="488" height="515" alt="image" src="https://github.com/user-attachments/assets/9b5d14b6-90eb-4958-9e98-dcd54526f8d3" />

## LAB STEPS & DELIVERABLES:

1.

#### *Pre-requisites*

Make sure you can do the following before progressing in the lab (this step is extremely important for the success of your lab).

```
rw01 can ping web01 via its static route, rw01 can browse to web01
wks01 can browse web01
wks01 can browse wazuh 
web01 can ping wazuh

```

After going through all of the pre reqs I failed none. Time to start the lab.

2.

#### *Configuring fw01*

On `fw01` run these commands;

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

3.

#### *Creating default drop and log rules across fw01*

Still on `fw01` run these commands:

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

Then on `rw01` try to ping `web01` this should fail.

<img width="709" height="194" alt="{805B559E-94DB-4148-AF5E-D493507655F4}" src="https://github.com/user-attachments/assets/1e307147-2a72-4280-b526-34b37b15dd71" />

On `fw01` you can run this command to view the log.

```
tail -f /var/log/messages.1 | grep WAN
```

### Deliverable 1:

<img width="800" height="245" alt="{A127671F-7B25-4FCA-8813-A3FD2C744390}" src="https://github.com/user-attachments/assets/00bb8178-f1e9-4fac-9ece-5a4bac535a66" />

4.

#### *Allow http inbound*

On `fw01` run these commands:

```
configure
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"
set firewall ipv4 name WAN-to-DMZ rule 1 action accept
set firewall ipv4 name WAN-to-DMZ rule 1 state established
commit
save
```

Test a connection to `web01` this should still fail.

<img width="565" height="148" alt="{0D2E92F1-98B8-4B4A-B262-A9FAF822A015}" src="https://github.com/user-attachments/assets/c28c4c38-271e-4a97-903b-ad512ece74c4" />

5.

#### *Allowing established connections back out again*

Still on `fw01` run this commands:

```
configure
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 state established
commit
save
```

### Deliverable 2:

<img width="912" height="728" alt="{EAA1938B-2AA3-43FD-99D7-5FD62882704F}" src="https://github.com/user-attachments/assets/ac192179-6362-48bb-b4ce-fa4781fcac7c" />

6.

#### *DMZ and LAN Traffic Firewalls*

Still on `fw01` run these commands. 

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

They should look like this:

<img width="732" height="361" alt="{F4C3775C-552E-4211-AB6C-61215748DEEE}" src="https://github.com/user-attachments/assets/e851f0f6-6a94-47b1-a7ff-9baa2075770f" />

7.

#### *Wassup with Wazuh?*

### Deliverable 3:

Run these commands:

```
cat /var/log/messages.1 | grep 1514 | head -1
cat /var/log/messages.1 | grep 1515 | head -1
```

<img width="1033" height="266" alt="{10DA05CE-BFDF-460C-AE02-5A3E4DC079CB}" src="https://github.com/user-attachments/assets/f24f0ee4-2983-4afb-a58d-2625ff831de0" />


8.

#### *Allow Wazuh agent communications*

Now on `fw01` run these commands:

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

It should look like this:

<img width="802" height="263" alt="{26F455DB-E71F-401C-8FCC-D2E3544C1976}" src="https://github.com/user-attachments/assets/b0a4ebe4-a35f-488f-ade1-3d316ed3e0ee" />

9.

#### *Allowing established Wazuh traffic back*

Now run these commands next:

```
configure
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log
set firewall ipv4 name LAN-to-WAN rule 1 action accept
set firewall zone WAN from LAN firewall name LAN-to-WAN
commit
save
```

### Deliverable 4:

This is a screenshot of the rule 1 for LAN-to-DMZ

<img width="697" height="215" alt="{A527ED9C-DB74-4C49-B2FB-8B66454F7A69}" src="https://github.com/user-attachments/assets/c31bba49-b14b-4cc2-b190-43d01e790bbd" />

10.

#### *Configure LAN-TO-WAN Firewall & Configure WAN-TO-LAN Firewall*

Next run these commands:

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

Should look like this:

<img width="702" height="204" alt="{49716EEE-0234-4CD6-9695-5FF18AB54D15}" src="https://github.com/user-attachments/assets/0e0c5135-041d-477e-a2dc-ad2902658132" />

### Deliverable 5:

Browser to champlain on `wks01`.

<img width="724" height="313" alt="{92D5C249-AE11-42A2-9E5E-9B0CCCC72018}" src="https://github.com/user-attachments/assets/8a57743f-e998-4eb0-95ed-7d691b7d81b0" />

11.

#### *Configure LAN to DMZ Firewall*

We need to go back to `fw01` and set these rules:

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

12.

#### *DMZ to LAN Firewall*

### Deliverable 6:

<img width="545" height="265" alt="{49C7CF22-DC36-491A-AFF2-80F2A88F8CC7}" src="https://github.com/user-attachments/assets/75ea3f68-7009-45be-a6ed-559b7c7f0154" />

Then try to ssh from `mgmt01` to `web01` with a fake username like this:

<img width="783" height="258" alt="{9FEA4DFC-02D1-4413-8A37-F115BA8A9D22}" src="https://github.com/user-attachments/assets/e6c5c7b8-0634-47d7-9fb7-f6ef7d287417" />

### Deliverable 7:

If you forget the default pass for wazuh run this on the host `sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt`

<img width="873" height="542" alt="{C013EAA7-FD84-487E-8EBA-C55AC50EBBAD}" src="https://github.com/user-attachments/assets/ec01ac96-2e15-4754-92a2-ed30484a1ebe" />

13.

#### *Configuring fw-mgmt*

Now that I done with `fw01` we need to set rules on `fw-mgmt`

Run these commands on `fw-mgmt`:

```
configure

set firewall zone LAN member interface eth0
set firewall zone MGMT member interface eth1

set firewall ipv4 name LAN-to-MGMT default-action drop
set firewall ipv4 name LAN-to-MGMT enable-default-log
set firewall ipv4 name LAN-to-MGMT rule 1 action accept
set firewall ipv4 name LAN-to-MGMT rule 1 state established enable
set firewall ipv4 name LAN-to-MGMT rule 10 action accept
set firewall ipv4 name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 10 protocol TCP
set firewall ipv4 name LAN-to-MGMT rule 10 destination port 1514,1515
set firewall ipv4 name LAN-to-MGMT rule 20 action accept
set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp
set firewall zone MGMT from LAN firewall name LAN-to-MGMT

set firewall ipv4 name MGMT-to-LAN default-action drop
set firewall ipv4 name MGMT-to-LAN enable-default-log
set firewall ipv4 name MGMT-to-LAN rule 1 action accept
set firewall ipv4 name MGMT-to-LAN rule 1 state established enable
set firewall ipv4 name MGMT-to-LAN rule 10 action accept
set firewall ipv4 name MGMT-to-LAN rule 10 destination address 172.16.150.0/24
set firewall ipv4 name MGMT-to-LAN rule 20 action accept
set firewall ipv4 name MGMT-to-LAN rule 20 destination address 172.16.50.0/29
set firewall zone LAN from MGMT firewall name MGMT-to-LAN

commit
save
```

### Deliverable 8:

Run these commands:

```
wget http://172.16.50.3
ping 172.16.150.10
ping champlain.edu
```

*Couldn't get the wget to work*

<img width="550" height="533" alt="{27DB1C4B-2B93-4EA2-AC40-AF6C3F4C1FF6}" src="https://github.com/user-attachments/assets/1571a141-4eed-4d88-8bbf-4de9ab5b9479" />

### Deliverable 9:

<img width="524" height="586" alt="{9794C56F-6A28-4D96-8354-AF3CBEB0D982}" src="https://github.com/user-attachments/assets/f039733f-a679-4672-a558-98843c8c6a0c" />

### Deliverable 10:

<img width="760" height="608" alt="{CAB9319B-607A-4B6F-9246-4F0D8B14183A}" src="https://github.com/user-attachments/assets/b5bcfa1a-677e-428b-829a-059fe5ed3429" />

### Deliverable 11:

<img width="770" height="513" alt="{638BA014-7933-40A9-BA1C-821B842356B8}" src="https://github.com/user-attachments/assets/bc90dc69-7c9f-4ecc-b88f-f3af953c9280" />

### Deliverable 12:

<img width="929" height="322" alt="{16AD8A9D-538E-45CD-89D3-1C55C0BC7DC8}" src="https://github.com/user-attachments/assets/915e8eac-3a74-4731-83b6-a9d87f16d221" />

<img width="844" height="431" alt="{3D63A7B5-19B3-473A-8550-924F7F9BB2F2}" src="https://github.com/user-attachments/assets/37f6332a-34ed-4f87-b394-b028723efd10" />

