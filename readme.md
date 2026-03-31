# 🚀 Multi-Account AWS Governance Setup using AWS Organizations and SCP

---

## 📌 Project Overview

This project demonstrates how to implement centralized governance across multiple AWS accounts using AWS Organizations and Service Control Policies (SCPs).

The goal is to enforce security, cost control, and compliance across Development, Testing, and Production environments.

---

## 🧠 Scenario

An organization manages multiple AWS accounts:
- Development Account
- Testing Account
- Production Account

Challenges faced:
- No centralized control ❌
- Developers creating expensive resources ❌
- Security policies not enforced ❌

Solution:
👉 Implement AWS Organizations with SCPs

---

## 🎯 Objective

- Enforce security policies  
- Restrict unauthorized actions  
- Control cloud costs  
- Ensure compliance across accounts  

---

## 🏗️ Architecture

- Root (Management) Account  
- Organizational Units (OUs):
  - Dev OU  
  - Test OU  
  - Prod OU  
- Member accounts under each OU  
- SCPs applied at OU and root level  

---



## ⚙️ Implementation Steps

### 1️⃣ Create AWS Organization
- Enabled **All Features**
- Created Organization successfully


---

### 2️⃣ Create Organizational Units

- Dev OU  
- Test OU  
- Prod OU  

📸
![OU Created](screenshots/screenshot1_organization_created.png)

---

### 3️⃣ Add Accounts to OUs

- Dev account → Dev OU  
- Test account → Test OU  
- Prod account → Prod OU  

📸
![Accounts in OU](screenshots/screenshot2_accounts_in_ou.png)

---

## 🔐 Service Control Policies (SCP)

### 🔴 EC2 Restriction Policy

- Denies large EC2 instances in Dev account  
- Allows only small instance types  

📸
![SCP Dev](screenshots/screenshot3_scp_dev_ec2_restriction.png)

---

### 🔴 CloudTrail Protection Policy

- Prevents stopping or deleting CloudTrail  

📸
![CloudTrail SCP](screenshots/screenshot4_scp_cloudtrail_protection.png)

---

### 🔴 Region Restriction Policy

- Allows only approved regions:
  - ap-south-1  
  - us-east-1  
- Blocks all other regions  

📸
![Region SCP](screenshots/screenshot5_scp_region_restriction.png)

---

## 🧪 Validation

### ✅ Test 1: EC2 Restriction

- Tried launching large instance  
- Access Denied ❌  

📸
![EC2 Denied](screenshots/screenshot6_ec2_launch_denied.png)

---

### ✅ Test 2: CloudTrail Protection

- Tried stopping CloudTrail  
- Operation denied ❌  

📸
![CloudTrail Denied](screenshots/screenshot7_cloudtrail_denied.png)

---

### ✅ Test 3: Region Restriction 

- Switched to restricted region  
- Tried creating key pair  

❌ Error received:

> explicit deny in a service control policy

📸
![SCP Deny](screenshots/screenshot8_scp_explicit_deny.png)

---

## 🔐 Governance Strategy

- Centralized control using AWS Organizations  
- Enforced policies using SCP  
- Restricted high-cost resources  
- Protected audit logging  
- Limited region usage  

---

## 📈 Benefits

- Improved security ✅  
- Cost optimization ✅  
- Compliance enforcement ✅  
- Reduced human errors ✅  

---

## ⚠️ Challenges

- Understanding SCP vs IAM  
- Region-based resource errors  
- Proper policy attachment  

---

## 🎯 Conclusion

This project successfully demonstrates centralized governance using AWS Organizations and SCPs. It ensures secure, compliant, and cost-effective cloud operations across multiple AWS accounts.

---

## 📦 Folder Structure
project/
│
├── README.md
└── screenshots/
├── screenshot1_organization_created.png
├── screenshot2_ou_structure.png
├── screenshot3_accounts_in_ou.png
├── screenshot4_scp_dev_ec2_restriction.png
├── screenshot5_scp_cloudtrail_protection.png
├── screenshot6_scp_region_restriction.png
├── screenshot7_ec2_launch_denied.png
├── screenshot8_cloudtrail_denied.png
└── screenshot9_scp_explicit_deny.png

---

## 🙌 Author

**Aditi Kulkarni**  
Cloud / DevOps Enthusiast 🚀

---
