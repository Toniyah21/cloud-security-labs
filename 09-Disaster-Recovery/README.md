# Backup and Disaster Recovery Testing

[Back to lab portfolio](../README.md)

## Overview
I simulated a system failure and tested recovery from an existing backup in a controlled cloud lab.

## Technologies and Tools
OpenStack, Linux, SSH, web server, MySQL, checksums

## Tasks Performed
- Reviewed available backups and recorded backup image integrity information.
- Simulated a failure by deleting a test web server virtual machine.
- Restored the server and checked website and database availability.
- Resolved minor command syntax and SSH connection issues.
- Compared checksums and measured recovery time.
- Practiced incremental backup recovery.

## Results and Takeaways
The documented recovery took **918 seconds (15 minutes and 18 seconds)**. The website and database were accessible, and the report records matching original and recovered checksums. I proposed testing a smaller VM flavor to improve recovery time, but that optimization was not tested.

## Academic Context
Completed as part of the Fall 2026 Cloud Security course at Southern Illinois University Carbondale, using a guided academic lab environment.

Source lab: *Fundamentals of Cloud Security*, First Edition, Lab 10 — OpenStack Backup and Recovery Testing. This portfolio entry summarizes my lab work; original course instructions and raw screenshots are not reproduced.

## Screenshot Evidence

Recovery time calculation showing 918 seconds (15 minutes and 18 seconds). Shell identifiers redacted.

![recovery time](recovery-time.png)

Screenshot cropped from my academic lab report; identifying details may be redacted.
