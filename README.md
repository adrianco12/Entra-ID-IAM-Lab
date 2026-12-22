# Microsoft Entra ID & Hybrid IAM Home Lab

A hands-on, zero-cost hybrid Identity and Access Management (IAM) home lab simulating an enterprise environment (`apex.local`). This repository pairs an on-premises Windows Server 2022 Active Directory domain controller with Microsoft Entra ID to practice Zero Trust controls, identity lifecycle management, and governance aligned with **Microsoft SC-300** exam objectives.

## Lab Environment
* **On-Premises Domain:** `apex.local` (NetBIOS: `APEX`)
* **Domain Controller:** `DC01.apex.local` (Windows Server 2022 on VirtualBox)
* **Cloud Tenant:** Microsoft Entra ID (with P2 / E5 trial capabilities)

---

## [Phase 1: Hybrid Environment Setup](Phase-1-Hybrid-Environment-Setup)
*Goal: Building the on-premises AD DS environment and establishing hybrid identity sync with Microsoft Entra ID.*

* **Step 1: [Architecture Overview](Phase-1-Hybrid-Environment-Setup\Step%201_Architecture_Overview.pdf)** — Defined the hybrid topology and explained why I chose the architecture in this lab. 
* **Step 2: Entra ID Tenant and Windows Server Setup** — Provisioned the Entra ID tenant and configured the Windows Server 2022 VM in VirtualBox.
* **Step 3: Promoting to Active Directory Domain Controller** — Installed AD DS and promoted `DC01` to establish the `apex.local` forest and domain.
* **Step 4: Creating Organizational Units and Accounts** — Built the `ApexCorp` OU structure and created test user accounts to simulate existing on-prem data.
* **Step 5: Deploy Entra Cloud Sync (Hybrid Identity)** — Installed the provisioning agent on `DC01` and connected our on-prem AD server to Entra ID. 
---

## Phase 2: Authentication, Access & Zero Trust (SC-300) 
*Goal: TBD *

---

## Phase 3: Identity Governance & Lifecycle Management (SC-300) 
*Goal: TBD*


---
