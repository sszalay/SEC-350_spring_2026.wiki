## LAB 4.1 Wazuh

<img width="488" height="515" alt="{8C607D2B-8037-4E05-80EF-37F7687019D5}" src="https://github.com/user-attachments/assets/71e89be8-76ea-449c-93a6-f496cd5f7af6" />

## LAB STEPS & DELIVERABLES:

1.

#### *Installation*

Open `mgmt01` with chrome remote desktop and ssh to `wazuh` then copy and paste this command onto wazuh:

```
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
```

Once it finishes installing it will give you the default login creds:

Search `https://172.16.200.10` and login:

### Deliverable 1:

<img width="761" height="605" alt="{4D0427E9-A4C8-4B8A-AFF4-FFF36561B743}" src="https://github.com/user-attachments/assets/10294f85-20b6-4515-8e20-2edc64f966dd" />

2.

#### *Wazuh/OSSEC Agent on web01*

At the top click `Wazuh > Management > Groups`. Then click `add new group` and create a new group called linux.

<img width="317" height="218" alt="{04423E21-497E-466A-BD62-C6E93460FF84}" src="https://github.com/user-attachments/assets/f3896c2a-0eca-4d62-88b2-3c24403df957" />

Then click `Wazuh > Agents`. Then input these settings:

```
Red Hat / CentOS
CentOS6 or higher
x86_64
172.16.200.10
linux
```

Then ssh to `web01` and run this command:

```
sudo yum install chkconfig
```

Then you can run the command you got from wazuh:

```
sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm
```

After it installs you can run these commands to enable and start the agent:

```
sudo systemctl status wazuh-agent
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
sudo systemctl daemon-reload
```

### Deliverable 2:

<img width="918" height="702" alt="{C98E5DFC-A37F-4C2B-84F3-280886294103}" src="https://github.com/user-attachments/assets/b9191dfb-b2ff-434d-a268-30135cfdb383" />

### Deliverable 3:

Try to ssh to `web01` with an invalid user and screenshot wazuhs alert for this login attempt:

<img width="771" height="612" alt="{35448FEF-6399-4F76-8123-E25A83C65EC9}" src="https://github.com/user-attachments/assets/b4b86060-ac8d-45cf-9abf-278ca7d5d47f" />







