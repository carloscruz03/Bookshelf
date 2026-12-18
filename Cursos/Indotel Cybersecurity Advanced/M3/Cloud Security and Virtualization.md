#IndotelCourse
#### Cloud vulnerability evaluation

A cloud vulnerability evaluation is an exhaustive and systematic process who focus in identifying vulnerabilities and potential threats in the organization's digital infrastructure. The fundamental process in this evaluation is to mitigate risks, identify areas that require upgrades and guarantee that the data is protected from cyberattacks.

This is a critical process through the migration from a legacy system or on-premise to a cloud space with the goal of modernize the current architecture to a new environment.

Previous to the evaluation of the infrastructure, to efficiently identify vulnerabilities, we first need to validate which are those critics assets that we have. It's fundamental the evaluation to mitigate risks, identify the critic assets and guarantee that the data is protected from cyberattacks. 

Prisma Cloud, Qualis, Nexus and other more are some of the tools that allows us to identify vulnerabilities scanning elements that are already cataloged as vulnerabilities. They are updated based on a database that contains information about all the vulnerabilities that exist related to the current organization infrastructure. 

Some of the methodologies to evaluate risks are:

###### 1. Inventory and Discovery

Complete enumeration of all resources deployed in the cloud, identifying assets and associated risks. A common challenge is "Shadow IT", which refers to the use of unauthorized applications.

###### 02. Risk Cataloging

Development of a generic risk catalog focused on broad categories such as regulatory compliance, security, operations, cost, data, and artificial intelligence to avoid constant adjustments.

###### 03. Risk Analysis

Evaluation of risk probability using various data sources, including public benchmarks, internal historical data, and assessment of the effectiveness of existing controls.

###### 04. Review and Validation

Continuous risk evaluation with scheduled periodic reviews and constant updates of governance policies to address new risks and maintain relevance. This can be part of the inside control.

We can use a calculation process called: Vulnerability Common System or VCS. This process allows us to...

The core function of the cybersecurity analyst is that after the results are given **analyze** them and give back a security recommendation.

## Main Configuration Errors

Despite the sophisticated security mechanisms offered by cloud providers, human error remains the most exploited attack vector. Cloud configuration errors are one of the leading causes of data breaches, even surpassing technical failures. These can happen by misconfigurations made by the engineer. This makes it become the most attacked vector.

The complexity of multi-cloud environments, where organizations must manage different configurations and security policies for each provider, exacerbates this problem and makes errors more likely. 

Cloud misconfigurations can lead to four critical error categories:

#### Excessively Permissive Permissions

Granting users, service accounts, or resources more privileges than necessary violates the principle of least privilege. Includes unused access keys and security groups with inbound access rules that expose sensitive ports to the internet.

#### Lack of Multi-Factor Authentication

The absence of MFA removes a crucial layer of security, making accounts and applications vulnerable to phishing or brute-force attacks on inherently insecure static passwords.

#### Default Public Storage

Configuring resources like S3 buckets or AMI images for public access without justification exposes sensitive data, allowing anyone with an account in the cloud to launch instances with confidential information.

#### Inadequate Patch Management

The lack of rigorous patch management in systems and applications leaves environments vulnerable to the exploitation of known flaws, creating windows of opportunity for attackers.

>If we have an infrastructure, then we need to have a security plan to maintain it updated, and if we can't keep it updated, then we need to have additional controls to mitigate the risks.
#### Comparison of Common Errors by Platform

| **Error Category**          | **Risk Description**                        | **AWS**                                   | **Azure**                                         |
| --------------------------- | ------------------------------------------- | ----------------------------------------- | ------------------------------------------------- |
| **Excessive Permissions**   | Facilitates lateral movement and data theft | EC2 security groups with 0.0.0.0/0 access | Network security groups with permissive rules     |
| **Public Storage**          | Exposes sensitive data to the internet      | Public S3 buckets, public AMIs            | Storage accounts with unintentional public access |
| **Insufficient Monitoring** | Hinders detection of anomalous activities   | Lack of CloudTrail or configured alerts   | Absence of centralized logs in Monitor            |

#### Vulnerability Scanning Tools

Early detection of issues allows organizations to remediate them before they can be exploited by an attacker, transforming the approach from reactive to proactive. This detections can be done thanks to using tools that perform processes like:

- Automated vulnerability scanning in infrastructure and applications
- Fuzzing to evaluate handling of malicious inputs
- Validation of compliance with CIS standards
- Cloud Security Posture Management (CSPM)
- Usage of the cybersecurity international frameworks like NIST

Some of the featured solutions are:

- **Xygeni:** Platform that integrates with DevSecOps workflows, offers prioritization based on severity and impact, scalable for hybrid environments. We use code libraries, SAS, cloud configurations, etc. This is more external.
    
- **Tenable:** Focuses on continuous monitoring using machine learning to prioritize vulnerabilities according to threat likelihood. More general, analyzing infrastructure. This is more internal.

>The usage of the tools may depend on the programming language that the organization uses.