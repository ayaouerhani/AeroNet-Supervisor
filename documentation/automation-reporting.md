# Python Automation & Automated Reporting

## 1. Overview

Python was used to automate the collection of monitoring information from Zabbix and the generation of infrastructure reports.

The objective was to reduce manual reporting tasks and provide structured information about monitored devices.

## 2. Automation Workflow

The automated reporting workflow included the following steps:

1. Connect to the Zabbix API.
2. Retrieve monitored devices and their statuses.
3. Process the collected monitoring information using Python.
4. Generate a structured HTML report.
5. Convert the HTML report into PDF format using wkhtmltopdf.
6. Send the generated report by email using SMTP.
7. Schedule the reporting process with Cron.

## 3. Technologies Used

- Python
- Zabbix API
- HTML
- wkhtmltopdf
- SMTP
- Cron

## 4. Watchdog Mechanism

A Python-based Watchdog mechanism was developed to check device availability.

Its main functions included:

- Checking device availability.
- Identifying devices reported as DOWN.
- Generating alert reports.
- Sending automatic email notifications.

## 5. Validation

The automation workflow was tested in the laboratory environment.

The validation covered:

- Retrieving monitoring information.
- Generating HTML reports.
- Converting reports into PDF.
- Email notification delivery.
- Scheduled execution using Cron.

## 6. Technical Limitation

During testing, VMware NAT network isolation affected some device availability checks and could generate false DOWN states.

This limitation was identified during the validation process.

## 7. Outcome

The automation reduced the need for manual report preparation and provided a structured reporting workflow based on Zabbix monitoring data.

**Note:** This document describes the implemented work. The automation source code is not published in this repository.
