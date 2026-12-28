# Testing, Validation & Technical Limitations

## 1. Testing Overview

The AeroNet Supervisor project was tested in a laboratory environment using GNS3 and VMware Workstation.

The purpose of testing was to validate network connectivity, monitoring functions, and automated reporting.

## 2. Network Testing

The following tests were performed:

- Inter-VLAN connectivity tests.
- Network communication verification.
- NAT/PAT configuration tests.
- Connectivity checks between network segments.

## 3. Monitoring Testing

The monitoring environment was validated through:

- SNMP data collection.
- Network device integration into Zabbix.
- Device availability monitoring.
- Trigger and alert verification.

## 4. Automation Testing

The automation components were tested to verify:

- Information retrieval through the Zabbix API.
- HTML report generation.
- PDF report conversion.
- Email notification delivery.
- Scheduled execution using Cron.
- Watchdog availability checks.

## 5. Identified Limitations

During the laboratory validation, VMware NAT network isolation affected the Watchdog availability checks for some devices.

This could result in false DOWN states.

This limitation was identified as an area requiring further improvement.

## 6. Conclusion

The tests validated the main network, monitoring, and reporting components within the laboratory environment.

The project provided practical experience in network administration, Linux services, infrastructure monitoring, Python automation, and technical troubleshooting.

**Environment:** GNS3 and VMware Workstation.

**Deployment status:** Laboratory implementation and validation. No production deployment on OACA's operational network is claimed.
