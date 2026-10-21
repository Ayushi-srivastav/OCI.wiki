Lab Objective

Configure OCI Cloud Guard for Security Posture Management, create a monitored target, review detector rules, identify a security problem, and process the problem using an appropriate remediation action.
What is OCI Cloud Guard?
OCI Cloud Guard is a cloud-native security service that continuously monitors OCI resources and activities to identify security weaknesses, misconfigurations, and potentially risky activity.
It provides a centralized view of the security posture of OCI resources and can recommend or automate corrective actions.

What is Security Posture Management?
Security Posture Management focuses on continuously checking the cloud environment against security best practices and identifying configurations that could introduce risk.

For example:

Publicly accessible resource
Weak IAM configuration
Missing MFA
Insecure network configuration
Risky user activity
Cloud Guard can detect these conditions and generate security problems.

Important Cloud Guard Components
1. Target

A Target defines the scope of resources that Cloud Guard monitors.

For example:

```
Root Compartment
      |
      +-- Production
      |
      +-- Development
      |
      +-- Security
```

You can configure Cloud Guard to monitor the root compartment and its child compartments or a more limited scope.

2. Detector Recipe

A detector recipe contains rules that Cloud Guard uses to identify security problems.

There are Oracle-managed and user-managed recipes.

Examples include rules for:

Public resources
IAM/MFA issues
Network configuration
Object Storage exposure
Suspicious activity
3. Problem

When a detector identifies a security issue, Cloud Guard creates a Problem.

Example:

```
Detector Rule
     ↓
Public Object Storage Bucket detected
     ↓
Cloud Guard Problem
     ↓
Risk information + affected resource
```

4. Responder Recipe

A responder defines what action Cloud Guard can take when a problem is detected.

Responses can include:

Notification
Corrective/remediation action
Automatic response
User-confirmed response
Oracle notes that responder activity is logged as OCI Audit events.


<img width="1752" height="987" alt="image" src="https://github.com/user-attachments/assets/01b4260f-0448-47b4-8565-622aa09a7d30" />
<img width="1906" height="890" alt="image" src="https://github.com/user-attachments/assets/b0533007-d5a3-4691-9128-e3eaec2167d2" />
<img width="1917" height="1002" alt="image" src="https://github.com/user-attachments/assets/9b660df6-e402-4544-81e8-c08106f3aad1" />
<img width="1875" height="997" alt="image" src="https://github.com/user-attachments/assets/fa08ea4e-6245-4dd9-b081-eab727cbe48d" />
<img width="1880" height="920" alt="image" src="https://github.com/user-attachments/assets/5a2acd5e-e4d9-4e5b-b527-ece0e8d5ff8b" />
<img width="1882" height="970" alt="image" src="https://github.com/user-attachments/assets/87042486-de12-4064-9358-dfc1d4c19c81" />
<img width="1900" height="1012" alt="image" src="https://github.com/user-attachments/assets/6ee5d058-4d75-4c31-af9b-5addb35948a4" />
<img width="1896" height="452" alt="image" src="https://github.com/user-attachments/assets/a39956d8-f6e7-470a-a2f7-d3dcc2a5ad6c" />
<img width="1900" height="897" alt="image" src="https://github.com/user-attachments/assets/7999e912-bdc9-41ad-8f5c-8a69cfc5a711" />
<img width="1886" height="987" alt="image" src="https://github.com/user-attachments/assets/9ccc045d-4ecb-4b93-b6f2-72166d457af3" />
<img width="1875" height="976" alt="image" src="https://github.com/user-attachments/assets/ba92e115-e4b1-41eb-8869-f6772f8aa5b3" />
<img width="1917" height="651" alt="image" src="https://github.com/user-attachments/assets/13fb75f3-9376-4be7-ac15-c3ac56e13e2d" />

<img width="1906" height="962" alt="image" src="https://github.com/user-attachments/assets/ca7f510a-3332-45d2-bd40-11fc00e0fa71" />
<img width="1917" height="767" alt="image" src="https://github.com/user-attachments/assets/731e3dd9-7dd3-41fd-93a0-77a39607c217" />

