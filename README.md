# Cloud Identity, Access & Security Management System — AWS

A secure AWS project implementing Identity & Access Management (IAM) with Role-Based Access Control (RBAC), Password Policy + MFA, S3 Encryption, CloudTrail Auditing and Least-Privilege Validation.

**Region:** `ap-southeast-2` (Asia Pacific - Sydney)
**Submitted By:** shaik.shamrun / Learn Confident

---

## Project Overview

This project demonstrates how to securely manage users, permissions and data on AWS using best practices:

- Separate Users, Groups and Roles for clean access control
- No direct permissions to users — only through Groups / Roles
- Strong Password Policy + MFA for all users
- Encrypted S3 bucket for project files
- CloudTrail for auditing every login and action
- Access Denied test to prove Least-Privilege works

---

## 1. IAM Users

| User | Purpose |
| --- | --- |
| cloud-admin | Full admin access |
| cloud-developer | Developer access |
| cloud-viewer | Read-only access |
| s3ProjectUser | S3 project access only |

## 2. IAM Groups

| Group | Members |
| --- | --- |
| AdminGroup | cloud-admin |
| DeveloperGroup | cloud-developer |
| ViewerGroup | cloud-viewer |

## 3. IAM Roles

| Role | Purpose |
| --- | --- |
| AdminRole | Admin access via role assumption |
| DeveloperRole | Developer access via role assumption |
| ViewerRole | Read-only access via role assumption |
| S3ProjectRole | S3 project access via role assumption |

---

## 4. RBAC — Role-Based Access Control

| Role / Group | Policy Attached | Access Level |
| --- | --- | --- |
| AdminGroup | AdministratorAccess | Full Access |
| DeveloperGroup | PowerUserAccess | Almost Full, No IAM Management |
| ViewerGroup | ReadOnlyAccess | View Only |
| S3ProjectRole | S3ProjectAccessPolicy | S3 Bucket Only |

**Rule Followed:** Least Privilege — Each user gets only the access required for their work.

---

## 5. Password Policy

- Minimum Password Length: **8 characters**
- Password Expiry: **90 days**
- Requires: Uppercase, Lowercase, Number, Symbol
- Prevent Password Reuse: Enabled

## 6. Multi-Factor Authentication (MFA)

- MFA Enabled for **100% Users**
- cloud-admin — MFA Enabled
- cloud-developer — MFA Enabled
- cloud-viewer — MFA Enabled
- s3ProjectUser — MFA Enabled

> Password + MFA = Even if the password is leaked, the account remains safe.

---

## 7. S3 Bucket — Secure Storage

- **Bucket Name:** `cloud-identity-access-security-management-system-project-2026`
- **Region:** `ap-southeast-2`
- **Encryption:** SSE-S3 (Server-Side Encryption) Enabled
- **Public Access:** Blocked (Block Public Access ON)
- **Versioning:** Enabled
- **File Stored:** `35.ALUMNI ASSOCIATION.pptx`

---

## 8. Access Denied Test — Least Privilege Proof

Test performed to check whether a Viewer user can perform Admin actions.

- User: `cloud-viewer`
- Action: Tried to Create / Delete
- Result: **Access Denied**

**Conclusion:** Least Privilege is working correctly. Viewer can only view, cannot modify.

---

## 9. CloudTrail — Auditing

All actions are recorded in CloudTrail:

- `ConsoleLogin` — Who logged in and when
- `CheckMfa` — Whether MFA check was performed

## 10. Last Accessed — Access Analyzer

- **3 of 326 services** accessed
- The user accessed only 3 services, and did not access the remaining 323 services.
- This proves that no extra permissions were granted.

---

## Project Structure
cloud-identity-access-security-management-system-aws/
├── README.md
└── screenshots/
    ├── 01-iam-users.png
    ├── 02-iam-groups.png
    ├── 03-iam-roles.png
    ├── 04-s3-bucket.png
    ├── 05-password-policy.png
    ├── 06-mfa.png
    ├── 07-rbac.png
    ├── 08-access-denied.png
    └── 09-cloudtrail-last-accessed.png
    
---

## Screenshots

### 1. IAM Users
![IAM Users](screenshots/01-iam-users.png)

### 2. IAM Groups
![IAM Groups](screenshots/02-iam-groups.png)

### 3. IAM Roles
![IAM Roles](screenshots/03-iam-roles.png)

### 4. S3 Bucket
![S3 Bucket](screenshots/04-s3-bucket.png)

### 5. Password Policy
![Password Policy](screenshots/05-password-policy.png)

### 6. MFA
![MFA](screenshots/06-mfa.png)

### 7. RBAC
![RBAC](screenshots/07-rbac.png)

### 8. Access Denied Test
![Access Denied](screenshots/08-access-denied.png)

### 9. CloudTrail & Last Accessed
![CloudTrail](screenshots/09-cloudtrail-last-accessed.png)

---

## Key Learnings

- Difference between IAM Users, Groups & Roles
- RBAC & Least Privilege Principle
- Importance of MFA & Password Policy
- S3 Encryption & Public Access Block
- Auditing with CloudTrail
- Security Testing with Access Denied
