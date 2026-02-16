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


