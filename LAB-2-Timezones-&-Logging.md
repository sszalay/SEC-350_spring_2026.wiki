## Lab 2 Timezones & Logging

### Deliverable 8:

<img width="867" height="639" alt="Screenshot 2026-02-17 at 10 32 10 AM" src="https://github.com/user-attachments/assets/811dbbb8-163f-4396-94b8-d5aceabaad37" />

## LAB STEPS & DELIVERABLES:

1.

#### *rw01-scott*

Comment out this line here: `/etc/rsyslog.conf` Then restart the rsyslog service.

<img width="671" height="211" alt="{6A5024E2-3EF1-441C-9E93-D5D800D1059E}" src="https://github.com/user-attachments/assets/22bae424-7e1b-4ba8-bee8-2cb315fa5b62" />

```
sudo systemctl restart rsyslog.service
```

2.

### Deliverable 1:

```
logger -t test timingiseverything2
sudo cat /var/log/syslog | grep timingiseverything
```

<img width="592" height="108" alt="{A4FEBA95-81DB-4301-86AE-C3204D0CDD67}" src="https://github.com/user-attachments/assets/b6c6d8db-2202-44f1-8b19-2897b17cb15d" />


3.

#### *Apply changes to web01 and log01*

Now do the same thing but this time on `web01-scott`. Here is what line you should comment out on `/etc/rsyslog.conf`.

<img width="678" height="154" alt="{48079763-80A8-495D-8A91-4AE97CBADA23}" src="https://github.com/user-attachments/assets/a4c8afbd-e0e2-43ac-b0ae-0adb8e28b414" />

### Deliverable 2:

<img width="642" height="103" alt="{DC9679C9-2789-4FC4-AADE-4B2AA1730282}" src="https://github.com/user-attachments/assets/16ad301b-5741-472a-9f29-7fdfee04b143" />

4.

### Deliverable 3:

Same as deliverable 2 do the same thing but this time on `log01-scott`.

<img width="618" height="139" alt="{BA5313F5-F780-4A7B-A57A-0E51395A9A34}" src="https://github.com/user-attachments/assets/8963a683-7714-40fb-92cc-b85ec52c76c9" />

5.

#### *Set up mgmt01*

Cable `mgmt01` to be on the LAN.

<img width="515" height="153" alt="{88E983AE-7702-4D26-9E55-5F80034CECB1}" src="https://github.com/user-attachments/assets/a68f59d8-5f9d-4d38-ba63-4fb54316d69e" />

Add a new sudo user.

```
sudo adduser scott
sudo usermod -aG sudo scott
```

Then set the IP, DNS, and Gateway. Also set the hostname.

<img width="337" height="141" alt="{11A79088-F0AF-4CA8-B455-978311BE246E}" src="https://github.com/user-attachments/assets/8bd7bb8f-8175-4eb0-8fed-e16d7870a3fc" />

<img width="458" height="133" alt="{A1A35681-B675-4907-BB13-E95C79D2BEB0}" src="https://github.com/user-attachments/assets/1d95828d-4bc1-4206-8aeb-6599e2145683" />

Now go onto `fw01-scott` as we need to set some rules for everything to work.

First set of commands is:

```
configure
set nat source rule 20 description "NAT FROM LAN TO DMZ"
set nat source rule 20 outbound-interface name eth0
set nat source rule 20 source address 172.16.150.0/24
set nat source rule 20 translation address masquerade
commit
save
```

And then run these commands:

```
configure
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0./24
set service dns forwarding system
commit 
save
```

### Deliverable 4:

My mgmt01 wasn't able to connect to the internet so I was unable to get CRD setup. (I GOT MGMT TO CONNECT TO THE INTERNET. MAKE SURE WHEN YOU SET NAT SOURCE RULES THAT THE OUTBOUND INTERFACE IS ETH0)

<img width="494" height="177" alt="{4D00C483-DEF5-455F-A23C-3E52F0C6B654}" src="https://github.com/user-attachments/assets/b31c23f3-7f2e-49b6-bdd1-79791327234c" />

6.

#### *log01: Log Organization*

Comment these lines on `/etc/rsyslog.conf` on `log01`.

<img width="621" height="196" alt="{12E2B399-BF0C-41DF-9864-CCF373306462}" src="https://github.com/user-attachments/assets/7d564e23-f9d9-4337-ae8d-c1d34c6259fc" />

7.

#### *Custom rsyslog drop-in file*

On log01 run these commands:

```
cd /etc/rsyslog.d
curl -O https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
```

<img width="403" height="55" alt="Screenshot 2026-02-16 at 1 15 03 PM" src="https://github.com/user-attachments/assets/3997f4b9-88d6-4f3a-b57f-84de79a96f03" />

#### *Restart rsyslog and test*

### Deliverable 5:

<img width="1645" height="391" alt="Screenshot 2026-02-16 at 1 26 16 PM" src="https://github.com/user-attachments/assets/c59e7f48-aa72-401d-a89d-9a1debd662f2" />

8.

#### *Web01: Logging Authorization Events*

Add this line to `/etc/rsyslog.d/sec350.conf` on `web01`.

```
authpriv.* @172.16.50.5
```

<img width="301" height="80" alt="Screenshot 2026-02-16 at 2 51 26 PM" src="https://github.com/user-attachments/assets/09d8b786-89a8-4d68-b2c3-80792981ef50" />

After doing this make sure to restart rsyslog.

```
sudo systemctl restart rsyslog
```

#### *rw01->ssh->web01*

Try to ssh from `rw01` to `web01` but enter the wrong password. And do the same but wrong user. This will create logs on `log01`.

### Deliverable 6:

To get the screenshot below ssh from `mgmt01` to `log01` run these commands:

```
cd /var/log/remote-syslog/web01
cat 2026.02.16.sshd.log
```

<img width="1012" height="375" alt="Screenshot 2026-02-16 at 3 12 58 PM" src="https://github.com/user-attachments/assets/c672d830-311a-447f-a467-a6059d56176c" />

9.

#### *fw01: Logging Authorization Events*

Go onto `fw01` and run these commands:

```
configure
set system syslog remote 172.16.50.5 facility authpriv level info
commit
save
```

Then run `exit` until you are logged out. Then log back in but make sure that you have at least one failed password attempt.

10.

### Deliverable 7:

Make sure tree is installed on `log01` then run these commands:

```
sudo -i
cd /var/log/remote-syslog
tree
cat fw01-scott/2026.02.17.login.log | grep failure
```

<img width="1283" height="673" alt="Screenshot 2026-02-17 at 10 27 02 AM" src="https://github.com/user-attachments/assets/0904879e-ac0b-4c11-9838-72091f01463b" />
