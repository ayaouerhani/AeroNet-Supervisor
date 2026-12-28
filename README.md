# AeroNet Supervisor – Network Monitoring & Automation

## Project Overview

AeroNet Supervisor is a network monitoring and automation project developed during my internship at the Office de l’Aviation Civile et des Aéroports (OACA) in January 2026.

The project focused on designing a network infrastructure, implementing centralized monitoring, and automating infrastructure reporting.

**Important:** The technical environment was implemented and tested in a laboratory using GNS3 and VMware Workstation. It was not deployed on OACA's production network.

## Objectives

- Design a segmented network infrastructure using VLANs.
- Configure network connectivity and routing.
- Implement centralized infrastructure monitoring.
- Collect monitoring data using SNMP.
- Automate monitoring reports using Python and the Zabbix API.
- Generate and distribute reports automatically.

## Project Architecture
![AeroNet Supervisor Network Architecture](images/network-architecture.png)

## Technologies & Tools

- **Networking:** Cisco IOS, VLAN, Inter-VLAN Routing, NAT/PAT
- **Monitoring:** Zabbix, SNMP
- **Operating System:** Ubuntu Server, Linux
- **Database:** PostgreSQL
- **Automation:** Python, Zabbix API, Cron
- **Reporting:** HTML, PDF, wkhtmltopdf, SMTP
- **Laboratory Environment:** GNS3, VMware Workstation

## Main Components

### 1. Network Infrastructure

- Designed a segmented network architecture using VLANs.
- Configured Cisco router and switch.
- Implemented Inter-VLAN Routing using Router-on-a-Stick.
- Configured NAT/PAT.
- Performed connectivity tests between VLANs.

### 2. Centralized Monitoring

- Installed and configured Zabbix Server on Ubuntu Server.
- Configured PostgreSQL as the monitoring database.
- Integrated network devices using SNMP.
- Configured monitoring templates and triggers.
- Monitored infrastructure availability and performance.

### 3. Python Automation & Reporting

- Developed Python scripts integrated with the Zabbix API.
- Retrieved monitored device information and statuses.
- Generated structured HTML reports.
- Converted reports into PDF format using wkhtmltopdf.
- Automated email delivery using SMTP.
- Scheduled daily report generation with Cron.

### 4. Watchdog Mechanism

- Developed a Python-based monitoring mechanism.
- Checked device availability.
- Detected devices reported as DOWN.
- Generated alert reports and email notifications.

## Testing & Results

The project was tested in the laboratory environment through:

- Inter-VLAN connectivity tests.
- SNMP data collection.
- Infrastructure availability monitoring.
- Monitoring alert verification.
- Automated HTML and PDF report generation.
- Email notification tests.

## Limitations

During testing, network isolation related to VMware NAT affected the availability checks for some devices and could produce false DOWN states.

This limitation was identified during the laboratory validation phase.

## Skills Developed

- Network Administration
- Linux Administration
- Infrastructure Monitoring
- Python Automation
- API Integration
- Network Troubleshooting
- Technical Documentation

## Internship

**Organization:** Office de l’Aviation Civile et des Aéroports (OACA)  
**Period:** January 2026  
**Project:** AeroNet Supervisor

---

*This repository presents the project documentation and technical work. Source code and confidential organizational information are not published.*
