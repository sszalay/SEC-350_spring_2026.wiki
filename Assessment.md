## Assessment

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

<img width="1060" height="339" alt="Screenshot 2026-03-22 at 2 11 15 PM" src="https://github.com/user-attachments/assets/a7dfc49b-4396-4f9d-a1f6-bf54c3ae5e8b" />
