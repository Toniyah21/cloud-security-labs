# Secure Cloud Deployment

[Back to lab portfolio](../README.md)

## Overview
I practiced checking virtual machine images before deployment to reduce the risk of using compromised assets.

## Technologies and Tools
OpenStack CLI, Linux, Python-based image validation

## Tasks Performed
- Ran a provided image validation script against clean and compromised images.
- Reviewed validation success and failure messages.
- Uploaded and tagged validated images and identified quarantined images.
- Deployed a virtual machine from a trusted image.
- Tested a security pipeline that reported a failed image validation.

## Results and Takeaways
Observed successful validation for the clean image and a failure for the compromised image. A trusted-image instance reached the ACTIVE state. This demonstrated the value of security checks before deployment.

## Academic Context
Completed as part of the Fall 2026 Cloud Security course at Southern Illinois University Carbondale, using a guided academic lab environment.

Source lab: *Fundamentals of Cloud Security*, First Edition, Lab 04 — Secure Deployment in OpenStack. This portfolio entry summarizes my lab work; original course instructions and raw screenshots are not reproduced.
