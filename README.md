# Wazuh SIEM Home Lab

This is my first real SOC lab. I built it to actually understand how a SIEM works, not just watch videos about it.

I run everything on my laptop in VirtualBox. Nothing fancy, just a lot of troubleshooting.

## What I Built

- **1x Ubuntu VM** - Wazuh Manager (Manager + Indexer + Dashboard)
- **1x Windows VM** - Wazuh Agent
- **1x Kali VM** - Wazuh Agent

All on an isolated lab network: `192.168.10.0/24`

![Architecture](architecture.png)

| VM | IP | Role |
| --- | --- | --- |
| Ubuntu | 192.168.10.10 | Wazuh Manager |
| Windows | 192.168.10.30 | Wazuh Agent |
| Kali | 192.168.10.x | Wazuh Agent |

## How I Set It Up

### 1. The Manager
Installed Wazuh on Ubuntu. Checked it was actually running with:
```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard2. Windows Agent

 Windows agent
 
Installed the agent on Windows with the manager IP 192.168.10.10, 
Then started it:powershellsc start WazuhSvc
sc query WazuhSvcIt should say RUNNING.

 Kali Agent

On Kali I did the same thing but from terminal. I downloaded the agent package.
installed it with the manager IP, then started it:bashsudo systemctl enable wazuh-agent
                                                :sudo systemctl start wazuh-agent
sudo systemctl status wazuh-agentI also checked the agent was actually talking to the manager by looking at the logs:bashsudo tail -f /var/ossec/logs/ossec.log If it says Connected to the server, you know it's working.

What Actually Went Wrong (The Real Learning)

This lab took way longer than I expected because of small things:
1. Dashboard said "API Offline"
The manager was running but the dashboard couldn't talk to it. Fixed by restarting the dashboard service.
2. Ping failed between VMs
Windows Firewall was blocking it. I had to allow ICMP in:powershellnetsh advfirewall firewall add rule name="Allow Ping" protocol=icmpv4:8,any dir=in action=allow3. Keyboard / copy-paste not working in VirtualBox
I kept typing and nothing would capture in the VM. Fixed by turning on Auto Capture Keyboard in VirtualBox and installing Guest Additions. Also learned that copy-paste doesn't always work between host and VM, so I started typing commands manually.

How I Know It Works

Wazuh Dashboard shows both agents as ActiveWindows service shows STATE: RUNNINGI can ping the manager from Windows: ping 192.168.10.10 

What I Learned

How agents talk to a manager on port 1514.
How to read agent status instead of just assuming it worksHow. 
To troubleshoot when something says "Offline" but the service is running.
That 90% of SOC work is actuallytroubleshooting.

What's Next

Trigger a real alert (failed logins, file change).
Write a custom Wazuh rule.
Add Suricata for network detection.
