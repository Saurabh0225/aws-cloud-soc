# aws-cloud-soc
# AWS Cloud SOC Project (Free Tier)

## Overview
This project demonstrates a cloud-based Security Operations Center (SOC) implementation on AWS using native logging and monitoring services.

The goal was to simulate real-world attacks against a cloud workload, detect suspicious activity using logs, and perform incident response actions — all using AWS Free Tier resources.

---.

## Architecture
- AWS EC2 (public-facing Linux instance)
- IAM (admin and security configuration)
- CloudTrail (API and authentication logging)
- VPC Flow Logs (network traffic monitoring)
- CloudWatch (log storage and analysis)

---

## Attack Simulation
The following attack scenarios were simulated:
- Unauthorized SSH access attempts (brute-force behavior)
- Network reconnaissance and port scanning

All attacks were performed against my own AWS resources for security testing purposes.

---

## Detection & Analysis
- VPC Flow Logs were analyzed to identify repeated inbound SSH connections from a single external IP
- CloudTrail logs were reviewed to confirm that no successful authentication occurred
- Network and control-plane logs were correlated to understand attacker behavior

---

## Incident Response
- SSH access was restricted in the EC2 security group
- Public exposure was reduced to minimize attack surface
- The incident was documented following SOC best practices

---

## Cost Control
- AWS Free Tier resources only
- EC2 instances were stopped when not in use
- AWS Budgets configured to prevent unexpected charges

---

## Skills Demonstrated
- Cloud security monitoring
- Log analysis and correlation
- Incident detection and response
- AWS IAM and network security
- SOC analyst fundamentals

---

## Disclaimer
This project was created for educational purposes. All testing was performed on resources owned by me.
