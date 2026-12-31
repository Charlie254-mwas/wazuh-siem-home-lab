# Wazuh SOC Home Lab

A hands-on SOC lab built to practice log collection, File Integrity Monitoring (FIM), threat hunting, and custom detection rules with Wazuh SIEM.

## Lab Architecture

- **Wazuh Manager / Dashboard:** Ubuntu VM - `mwas-lab-VirtualBox` - 192.168.10.10
- **Windows Agent:** `DESKTOP-4IAOMFL` - 192.168.10.30
- **Kali Linux Agent:** Kali VM - same lab network 192.168.10.0/24
- **Platform:** VirtualBox, isolated lab network 192.168.10.0/24

![Architecture](architecture.png)

## Test 1: Agents Active - Windows + Kali

Both agents enrolled and reporting as **Active** to the Wazuh Manager:

- **Windows Agent:** `DESKTOP-4IAOMFL` - Active - sending Windows Event Logs and FIM events
- **Kali Linux Agent:** Kali VM - Active - sending syslog / system logs to the Manager

The Manager receives live logs from both hosts in realtime. This is confirmed in Endpoints Summary > Agents.

![Agents Active](01-agents-active.png)

## Test 2: File Integrity Monitoring (FIM)

**Test:** Created and modified a test file on the Windows Desktop:
`c:\users\mwas\desktop\soc text .txt.txt`

**Result in Wazuh Threat Hunting - search: `soc test .txt` - 3 hits**
Dec 31, 2026 @ 15:51:11 - File added to the system - Level 5 - Rule 554
Dec 31, 2026 @ 15:52:56 - Integrity checksum changed - Level 7 - Rule 550
Dec 31, 2026 @ 15:53:39 - Integrity checksum changed - Level 7 - Rule 550

Document details showed:
- `decoder.name: syscheck_integrity_changed`
- `syscheck.mode: realtime`
- `Size changed from '0' to '46'`, then `'46' to '33'`
- `rule.mitre.id: T1565.001 - Stored Data Manipulation`

Video proof: [Watch FIM Integrity Changed Video](https://youtu.be/1uRCPEPEU00)

## Test 3: Custom Detection Rule with ubuntu

**Goal:** Create a custom Wazuh rule on the Manager and prove it fires when triggered from ubuntu terminal.

**Step 1 - On Wazuh Manager (Ubuntu): Create the rule**

Added to `/var/ossec/etc/rules/local_rules.xml`:

```xml
<rule id="100002" level="12">
  <match>SOC-CUSTOM-TEST</match>
 <description>Charlie's Custom Rule - SOC Test Triggered</description> 

```

</rule>

      Step 2 

On Wazuh Manager:Restart and Validate.
sudo systemctl restart wazuh-manager
sudo /var/ossec/bin/wazuh-analysisd -t .
No errors - rule loaded. Dashboard took 1-2 minutes to come back after restart, then verified as Active

      Step 3 On ubuntu terminal Tester: 

Trigger the rule
From the ubuntu terminal:
bash :logger "SOC-CUSTOM-TEST brute force test"Waited 30 seconds for the log to be collected and indexed.

    Step 4 - On Wazuh Dashboard:

Hunt and Prove
In Threat Hunting / Discover, searched:java script SOC-CUSTOM-TEST

Result - 8 hits

Agent: mwas-lab-VirtualBoxfull_log.
SOC-CUSTOM-TEST brute force test rule.
Id: 100002 
rule.level: 12 
rule.description: charlies custom Rule -soc Test Triggered rule.
groups: local, syslog.

This proves the full detection loop: Manager rule -> terminal trigger on manager(logger) -> Manager ingestion -> Dashboard alert

Video proof: [Watch Custom Rule SOC-CUSTOM-TEST Video](https://youtu.be/ylblpmiaBYo)       
      
      ## Skills Demonstrated

- Wazuh Manager and Agent deployment - Windows, Kali, and Linux
- Log collection and Threat Hunting in Discover
- File Integrity Monitoring (FIM) in real-time mode
- MITRE ATT&CK mapping - T1553.001
- Custom rule creation, validation, and testing with Ubuntu as tester
- Alert investigation using Table and JSON document views



