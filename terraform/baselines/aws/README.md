# CGE-P Lab 5.2 – AWS Security Services Baseline

## Overview

This lab is part of my hands-on journey through **AJ Yawn’s CGE-P course at the GRC Engineering Club**. The objective is to understand how AWS-native security services establish a security baseline and support the implementation of NIST SP 800-53 Rev. 5 controls.

## Security Services and NIST Control Mapping

| AWS Service | NIST Control | Security Objective |
|---|---|---|
| AWS CloudTrail | AU-2 – Event Logging | Supports logging of security-relevant events and API activity. |
| AWS CloudTrail | AU-12 – Audit Record Generation | Generates audit records of AWS account and resource activity. |
| AWS CloudTrail | AU-10 – Non-repudiation | Supports accountability and attribution of recorded actions. |
| AWS Security Hub | RA-5 – Vulnerability Monitoring and Scanning | Aggregates vulnerability findings from integrated security services. |
| AWS Security Hub | SI-4 – System Monitoring | Centralizes security findings and supports security posture monitoring. |

## Implementation Objectives

- Establish an AWS security baseline using native security services.
- Enable audit logging and security event visibility.
- Centralize security findings to support risk identification.
- Map cloud security capabilities to applicable NIST controls.
- Leverage cloud-generated artifacts as compliance evidence.
- Support continuous monitoring and assessment readiness.

## Evidence and Validation

| Service | Supporting Evidence |
|---|---|
| AWS CloudTrail | Trail configurations, API activity logs, and log integrity validation results. |
| AWS Security Hub | Security findings, compliance check results, and integrated vulnerability findings. |

These artifacts support control assessments but must be evaluated against the applicable control requirements to determine effectiveness.


## Acknowledgment

Special thanks to **AJ Yawn and the GRC Engineering Club** for providing practical learning opportunities that bridge the gap between traditional GRC and modern security engineering.