# Centralized Monitoring System

## 1. Overview

A centralized monitoring system was implemented using Zabbix Server to supervise the laboratory network infrastructure.

The objective was to collect infrastructure information, monitor device availability, and detect potential incidents.

## 2. Monitoring Architecture

The monitoring environment was based on:

- **Zabbix Server:** Centralized monitoring platform.
- **Ubuntu Server:** Operating system hosting Zabbix.
- **PostgreSQL:** Database used to store monitoring information.
- **SNMP:** Protocol used to collect information from network devices.

## 3. Configuration and Integration

The following tasks were performed:

- Installed and configured Zabbix Server.
- Configured PostgreSQL as the monitoring database.
- Configured SNMP on monitored devices.
- Integrated network devices into Zabbix.
- Configured monitoring templates.
- Created triggers to detect abnormal conditions.

## 4. Monitoring and Validation

The monitoring system was tested to verify:

- Device availability.
- SNMP data collection.
- Monitoring information displayed in Zabbix.
- Trigger behavior and alert generation.

## 5. Outcome

The implementation provided centralized visibility into the laboratory infrastructure and helped identify device availability issues through monitoring alerts.

**Environment:** GNS3 and VMware Workstation laboratory.

**Note:** This implementation was validated in a laboratory environment, not deployed on OACA's production network.
