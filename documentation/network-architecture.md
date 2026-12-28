# Network Architecture

## 1. Architecture Overview

The project architecture combines network infrastructure, centralized monitoring, and automated reporting.

The technical environment was implemented and validated in a laboratory using GNS3 and VMware Workstation.

## 2. Main Components

### Network Layer
- Cisco router and switch.
- VLAN-based network segmentation.
- Inter-VLAN routing.
- NAT/PAT.

### Monitoring Layer
- Zabbix Server hosted on Ubuntu Server.
- PostgreSQL monitoring database.
- SNMP-based monitoring of network devices.

### Automation Layer
- Python scripts.
- Zabbix API integration.
- Automated HTML and PDF report generation.
- SMTP email notifications.
- Cron scheduling.

## 3. Monitoring and Reporting Workflow

1. Network devices expose monitoring information through SNMP.
2. Zabbix collects and processes monitoring information.
3. PostgreSQL stores monitoring data.
4. Python scripts retrieve information through the Zabbix API.
5. Reports are generated in HTML and PDF formats.
6. Reports and notifications are sent by email.

## 4. Architecture Diagram

The diagram below represents the main logical components and their interactions.

```mermaid
flowchart TD
    A[Laboratory Network] --> B[Cisco Router and Switch]
    B --> C[VLAN Segmentation]
    C --> D[Network Devices]
    D -->|SNMP| E[Zabbix Server]
    E <--> F[PostgreSQL Database]
    E -->|Zabbix API| G[Python Automation]
    G --> H[HTML Report]
    H --> I[PDF Report]
    I --> J[SMTP Email]
    G --> K[Watchdog]
    K --> J
```

**Environment:** GNS3 and VMware Workstation.

**Note:** This is a logical representation of the project components, not a production network topology.
