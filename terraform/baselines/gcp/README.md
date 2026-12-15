# Lab 5.4: GCP Security Services Baseline

## Overview

This lab explores the implementation of a cloud-native security services baseline within Google Cloud Platform (GCP) using Terraform and Infrastructure as Code (IaC).

The objective is to understand how security controls can be implemented programmatically to support governance, identity management, audit logging, security monitoring, and configuration enforcement.

The lab also examines the architectural differences between AWS and GCP, particularly in resource hierarchy, identity management, policy inheritance, and centralized governance.

## Lab Objectives

- Understand the GCP resource hierarchy and governance model.
- Explore cloud-native security services and their compliance capabilities.
- Understand GCP IAM roles, service accounts, and policy bindings.
- Implement security configurations using Terraform.
- Understand the differences between AWS SCPs and GCP Organization Policies.
- Support conditional deployment for environments without a GCP organization.
- Map cloud security capabilities to NIST SP 800-53 Rev. 5 controls.
- Establish repeatable and auditable security configurations through Infrastructure as Code.

## AWS vs. GCP Security Architecture

| Security capability | AWS | GCP |
|---|---|---|
| Centralized governance | AWS Organizations | GCP Organization |
| Resource grouping | Organizational Units | Folders |
| Resource isolation | AWS Accounts | GCP Projects |
| Identity management | AWS IAM | Google Cloud IAM |
| Workload identity | IAM Roles | Service Accounts and Workload Identity Federation |
| Workforce federation | IAM Identity Center | Workforce Identity Federation |
| Governance guardrails | Service Control Policies | Organization Policies |
| Audit logging | AWS CloudTrail | Cloud Audit Logs |
| Security posture management | AWS Security Hub | Security Command Center |
| Configuration monitoring | AWS Config | Security Command Center and Cloud Asset Inventory |
| Key management | AWS KMS | Cloud KMS |

These services provide comparable security capabilities but are not necessarily direct functional equivalents.

## GCP Resource Hierarchy

GCP organizes resources through a hierarchical governance structure:

- Organization
  - Folders
    - Projects
      - Cloud resources

IAM allow policies can be inherited from parent resources, while Organization Policies enforce supported configuration constraints across the resource hierarchy.

Unlike IAM policies, which determine who can perform an action, Organization Policies restrict how supported cloud resources can be configured or used.

Understanding this distinction is essential when evaluating access enforcement, least privilege, configuration management, and inherited security controls.

## Deployment Scenarios

### Scenario 1: GCP Environment With an Organization

An enterprise GCP environment may have an organization resource associated with Google Workspace or Cloud Identity.

This architecture supports centralized governance, hierarchical policy inheritance, and organization-level security configurations.

Where the required permissions and organization identifiers are available, organization-policy deployment can be enabled using:

    terraform init
    terraform validate
    terraform plan -var="enable_org_policy=true"
    terraform apply -var="enable_org_policy=true"

Review the Terraform execution plan before approving the deployment.

### Scenario 2: GCP Environment Without an Organization

Individual developers, students, and professionals using personal GCP accounts may have standalone projects without an associated organization resource.

Attempting to deploy organization-scoped resources in these environments may result in errors related to:

- Missing organization identifiers.
- Insufficient IAM permissions.
- Unsupported organization-level operations.
- Invalid parent resource references.
- Organization Policy API authorization failures.

To accommodate this scenario, the Terraform configuration can conditionally disable organization-policy resource creation.

Set the following variable:

    enable_org_policy = false

Alternatively, pass the variable directly through the Terraform CLI:

    terraform init
    terraform validate
    terraform plan -var="enable_org_policy=false"
    terraform apply -var="enable_org_policy=false"

The variable can also be defined within a terraform.tfvars file:

    enable_org_policy = false

This approach allows supported project-level security configurations to be deployed without attempting to create organization-policy resources that require an organization.

## Conditional Terraform Deployment

An example variable declaration:

    variable "enable_org_policy" {
      description = "Enable organization policy deployment"
      type        = bool
      default     = false
    }

Organization-policy resources can then use conditional resource creation:

    count = var.enable_org_policy ? 1 : 0

When the variable is set to false, Terraform excludes resources using this condition from the desired configuration.

This improves module portability across enterprise and standalone GCP environments.

**Important:** Disabling organization-policy deployment does not bypass existing inherited policies, grant additional permissions, or guarantee that other resources will comply with applicable constraints. If Terraform already manages organization-policy resources, changing this variable to false may also propose their destruction. Always review the execution plan.

## NIST SP 800-53 Rev. 5 Control Mapping

| Control | Control name | Supporting GCP capability |
|---|---|---|
| AC-2 | Account Management | IAM and identity lifecycle management |
| AC-3 | Access Enforcement | IAM policy bindings |
| AC-6 | Least Privilege | Restricted IAM roles and service account permissions |
| IA-2 | Identification and Authentication | Identity federation and authentication |
| AU-2 | Event Logging | Cloud Audit Logs |
| AU-6 | Audit Record Review, Analysis, and Reporting | Cloud Logging and security monitoring |
| AU-12 | Audit Record Generation | Cloud Audit Logs configuration |
| CM-2 | Baseline Configuration | Terraform-managed infrastructure |
| CM-6 | Configuration Settings | Organization Policies and Terraform configurations |
| CA-7 | Continuous Monitoring | Security Command Center and monitoring services |
| RA-5 | Vulnerability Monitoring and Scanning | Supported Security Command Center vulnerability detection capabilities |
| SI-4 | System Monitoring | Cloud Monitoring and Security Command Center |
| SC-12 | Cryptographic Key Establishment and Management | Cloud KMS |

These mappings identify supporting technical capabilities and do not independently establish full control compliance.

## Compliance Evidence

Potential assessment artifacts generated through this approach include:

- Terraform configuration files.
- Terraform execution plans.
- Terraform deployment results.
- IAM policy configurations.
- Service account configurations.
- Organization Policy configurations, where applicable.
- Cloud Audit Logs.
- Security Command Center findings, where enabled.
- Git commit history.
- Documented configuration exceptions.

For standalone projects, organization-level controls should be documented as not deployed or not applicable to the defined environment, subject to formal control applicability determination.

## Key Takeaways

- AWS and GCP implement centralized governance through different resource and identity models.
- IAM policies govern access, while Organization Policies enforce supported configuration constraints.
- Terraform conditional deployment improves portability across cloud environments.
- Security baselines must account for resource hierarchy, available permissions, and organizational boundaries.
- Infrastructure as Code supports repeatability, configuration consistency, and auditable evidence generation.
- Disabling an unavailable security capability does not automatically satisfy its associated compliance requirements.

## Conclusion

Lab 5.4 demonstrates the importance of understanding cloud-native security architecture when implementing compliance through code.

By leveraging Terraform and conditional resource deployment, security baselines can accommodate both enterprise GCP organizations and standalone project environments while maintaining transparency around implemented controls, configuration limitations, and compliance evidence.

**The control is the requirement. The code is the implementation. The evidence demonstrates its effectiveness.**

## Acknowledgments

AJ Yawn — GRC Engineering Club

Certified GRC Engineer Practitioner (CGE-P) Learning Journey