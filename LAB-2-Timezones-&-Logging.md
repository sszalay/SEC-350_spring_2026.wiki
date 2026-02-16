## Lab 2 Timezones & Logging

*"extra information or network diagram"*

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

### Deliverable 2:

Now do the same thing but this time on `web01-scott`. Here is what line you should comment out on `/etc/rsyslog.conf`.

<img width="678" height="154" alt="{48079763-80A8-495D-8A91-4AE97CBADA23}" src="https://github.com/user-attachments/assets/a4c8afbd-e0e2-43ac-b0ae-0adb8e28b414" />

<img width="642" height="103" alt="{DC9679C9-2789-4FC4-AADE-4B2AA1730282}" src="https://github.com/user-attachments/assets/16ad301b-5741-472a-9f29-7fdfee04b143" />

4.

