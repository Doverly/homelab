# Home security lab

I'm Derek Overly. I've spent more than 10 years in IT, much of it around Active Directory, Entra ID and Windows endpoints, and I'm moving into security operations. This is the lab I run at home to practice the blue team side of the job.

## What's running

This list was current in December 2026. It only includes what I run now, not what I plan to add.

| Part | What it is | What it's good for |
|------|------------|--------------------|
| Proxmox | Virtual machine host | Building, breaking and rebuilding machines without risk to anything real |
| Docker | Container host | Running tools without giving each one its own machine |
| Kasm | Browsers that run in containers | Opening a suspicious link somewhere other than my own computer |
| Suricata | Network intrusion detection | Alerting when traffic matches a known attack pattern |
| Zeek | Network traffic analysis | Keeping a searchable record of connections, DNS lookups and more |
| Ubuntu Server VM | Linux server | Linux administration and logs |
| Kali VM | Security testing system | Generating test activity inside the lab |
| Windows 11 VM | Workstation | Windows event logs and endpoint settings |

## Why Suricata and Zeek together

They answer different questions. Suricata tells you that something matched a rule. Zeek tells you what else that machine was doing before and after, whether or not a rule fired. An alert is where an investigation starts, and the Zeek logs are where you find out if it matters.

## How I use it

I test tools and configurations here before they go near a live system.

Outside the lab, the SIEM I've used most is Wazuh, and I've trained on Splunk and Microsoft Sentinel. My endpoint experience is mainly Microsoft Defender, with some time in Huntress.

## What I leave out

There are no IP addresses, hostnames, network diagrams or client details here, on purpose. A public map of a network helps the wrong people.

## More from me

I write about security and IT at [dereksdashboard.com](https://dereksdashboard.com).
