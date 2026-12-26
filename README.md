# Microsoft Entra ID & Hybrid IAM Home Lab

A hands-on, zero-cost hybrid Identity and Access Management (IAM) home lab simulating an enterprise environment (`apex.local`). This repository pairs an on-premises Windows Server 2022 Active Directory domain controller with Microsoft Entra ID to practice Zero Trust controls, identity lifecycle management, and governance aligned with **Microsoft SC-300** exam objectives.

## Lab Environment
* **On-Premises Domain:** `apex.local` (NetBIOS: `APEX`)
* **Domain Controller:** `DC01.apex.local` (Windows Server 2022 on VirtualBox)
* **Cloud Tenant:** Microsoft Entra ID (with P2 / E5 trial capabilities)

---

## [Phase 1: Hybrid Environment Setup](Phase-1-Hybrid-Environment-Setup)
*Goal: Building the on-premises AD DS environment and establishing hybrid identity sync with Microsoft Entra ID.*

* **Step 1: [Architecture Overview](Phase-1-Hybrid-Environment-Setup/1-Architecture_Overview.pdf)** — Defined the hybrid topology and explained why I chose the architecture in this lab. 
* **Step 2: [Entra ID Tenant and Windows Server Setup](Phase-1-Hybrid-Environment-Setup/2-Entra_ID_and_Windows_Server_Setup.pdf)** — Provisioned the Entra ID tenant and configured the Windows Server 2022 VM in VirtualBox.
* **Step 3: [Promoting to Active Directory Domain Controller](Phase-1-Hybrid-Environment-Setup/3-Promoting_to_AD_Domain_Controller.pdf)** — Installed AD DS and promoted `DC01` to establish the `apex.local` forest and domain.
* **Step 4: [Creating Organizational Units and Accounts](Phase-1-Hybrid-Environment-Setup/4-Creating_OUs_and_Accounts.pdf)** — Built the `ApexCorp` OU structure and created test user accounts to simulate existing on-prem data.
* **Step 5: [Deploy Entra Cloud Sync](Phase-1-Hybrid-Environment-Setup/5-Deploy_Entra_Cloud_Sync.pdf)** — Installed the provisioning agent on `DC01` and connected our on-prem AD server to Entra ID. 
---

## Phase 2: IAM Administration and Governance
*Goal: Practice the tasks of an IAM Analyst or Administrator such as performing the JML process, implementing automation, CA Policies, and audit reviews*

* **Step 1: [Employee Identity Lifecycle](Phase-2-IAM-Administration-and-Governance/1-Employee_Identity_Lifecycle.pdf)** — Performed the a joiner, mover, and leaver (JML) process, simulating the work of an IAM Analyst.
* **Step 2: Automating the Employee Identity Lifecycle** — Took we learned from the previous step and created automation scripts for efficiency, consistency, and auditability.
---

## Phase 3: TBD
*Goal: TBD*


---
