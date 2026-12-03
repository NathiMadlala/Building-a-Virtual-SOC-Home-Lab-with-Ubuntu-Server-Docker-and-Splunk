# Building-a-Virtual-SOC-Home-Lab-with-Ubuntu-Server-Docker-and-Splunk
This project involves building a virtual cybersecurity home lab using two VM to establish a basic (SIEM) environment.  The infrastructure consists of an Ubuntu Server VM running Docker Engine and Splunk Enterprise inside a container, alongside a Windows11 VM acting as an endpoint for generating security events and system logs. 

🚀 **Building My Own Virtual SOC Home Lab – Ubuntu Server, Docker & Splunk SIEM**

As part of my continuous cybersecurity learning journey, I have built a virtual home lab to develop practical skills in Linux administration, containerisation and SIEM infrastructure.

**Lab infrastructure:**
- Ubuntu Server 26.04.1 running Docker Engine.
- Splunk Enterprise deployed inside a Docker container.
- Windows 11 virtual machine for endpoint monitoring.
- SSH for remote server administration.
- Persistent Docker volumes for data retention.
- Configured Splunk ports:
  - 8000 – Splunk Web
  - 8089 – Management/API
  - 9997 – Indexer receiving
  - 1514/UDP – Syslog ingestion

One of my main objectives was to create a lightweight environment that automatically starts Splunk when the Ubuntu VM powers on, without requiring manual container startup commands.

**What I'm developing next:**
- Windows Sysmon telemetry collection.
- Centralised log forwarding.
- Splunk SPL queries and dashboards.
- Security event detection and investigation.
- Practical SOC monitoring scenarios.

This project is helping me bridge the gap between theoretical cybersecurity knowledge and practical SOC engineering skills.
