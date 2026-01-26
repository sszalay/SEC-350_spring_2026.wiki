## LAB 1.1 Routing and DMZ

<img width="583" height="533" alt="Screenshot 2026-01-26 at 2 32 11 PM" src="https://github.com/user-attachments/assets/5dce6b6c-2eda-4654-8a39-4485adb89f29" />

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


