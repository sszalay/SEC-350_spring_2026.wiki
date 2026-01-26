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

<img width="331" height="190" alt="Screenshot 2026-01-26 at 3 08 19 PM" src="https://github.com/user-attachments/assets/abf3087d-68cd-4954-9618-44c2fe3770aa" />

You can test to make sure it is set up with `ip a`

<img width="441" height="205" alt="Screenshot 2026-01-26 at 3 11 03 PM" src="https://github.com/user-attachments/assets/5760ceb5-01c5-437d-9028-7e1e579d1bc2" />

4.


