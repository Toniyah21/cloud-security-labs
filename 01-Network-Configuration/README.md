# Network Configuration

[Back to lab portfolio](../README.md)

## Overview
I configured virtual networks and tested how security rules and routing affect communication between cloud instances.

## Technologies and Tools
OpenStack Horizon, virtual networks, DHCP, security groups, SSH, ICMP

## Tasks Performed
- Created virtual networks and subnets with DHCP enabled.
- Deployed virtual machines and checked their assigned network addresses.
- Configured security groups for ICMP and SSH traffic.
- Connected two internal networks through a virtual router and tested connectivity.
- Practiced network isolation and static IP configuration.

## Results and Takeaways
Verified connectivity between instances using ping and SSH. This lab helped me understand how network segmentation, routing, and security groups work together.

## Academic Context
Completed as part of the Fall 2026 Cloud Security course at Southern Illinois University Carbondale, using a guided academic lab environment.

Source lab: *Fundamentals of Cloud Security*, First Edition, Lab 01 — Configure Networks. This portfolio entry summarizes my lab work; original course instructions and raw screenshots are not reproduced.

## Screenshot Evidence

Security group rules for ICMP and SSH in the controlled lab; unrestricted source ranges are not a production recommendation.

![security group rules](security-group-rules.png)

Screenshot cropped from my academic lab report; identifying details may be redacted.
