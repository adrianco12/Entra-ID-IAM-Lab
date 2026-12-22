# Microsoft Entra ID & Hybrid IAM Home Lab

A hands-on, zero-cost hybrid Identity and Access Management (IAM) home lab simulating an enterprise environment (`apex.local`). This repository pairs an on-premises Windows Server 2022 Active Directory domain controller with Microsoft Entra ID to practice Zero Trust controls, identity lifecycle management, and governance aligned with **Microsoft SC-300** exam objectives.

## Lab Environment
* **On-Premises Domain:** `apex.local` (NetBIOS: `APEX`)
* **Domain Controller:** `DC01.apex.local` (Windows Server 2022 on VirtualBox)
* **Cloud Tenant:** Microsoft Entra ID (with P2 / E5 trial capabilities)
* **Hybrid Integration:** Microsoft Entra Cloud Sync (Password Hash Sync)
* **Test Identities:** Marcus Vance (`mvance@apex.local`, SOC Analyst, SecOps) & Elena

---

## Phase 1: Hybrid Environment Setup ✅
*Foundation: Building the on-premises AD DS environment and establishing hybrid identity sync with Microsoft Entra ID.*

* **Step 1: Architecture Overview** — Defined the hybrid topology, naming conventions, OU hierarchy (`ApexCorp` → `Departments` → `SecOps`), and Zero Trust goals.
* **Step 2: Entra ID Tenant and Windows Server Setup** — Provisioned the Entra ID tenant and configured the Windows Server 2022 VM in VirtualBox.
* **Step 3: Promoting to Active Directory Domain Controller** — Installed AD DS and promoted `DC01` to establish the `apex.local` forest and domain.
* **Step 4: Creating Organizational Units and Accounts** — Built the `ApexCorp` OU structure and created test user accounts with populated attributes (`Department`, `Job Title`).
* **Step 5: Deploy Entra Cloud Sync (Hybrid Identity)** — Installed the provisioning agent on `DC01`, configured scoping filters, validated Password Hash Sync, and resolved VirtualBox clock-drift/Service Bus quarantine issues.

---

## Phase 2: Authentication, Access & Zero Trust (SC-300) 🚧
*Focus: Securing user sign-ins, automating group management, and enforcing Conditional Access.*

* **Step 1: Validate Hybrid Sign-Ins & Source of Authority (SoA)** — Test Password Hash Sync sign-ins via `myapps.microsoft.com` and verify on-premises attribute write-restrictions.
* **Step 2: Dynamic Groups & Administrative Units** — Build dynamic membership rules (e.g., `(user.department -eq "SecOps")`) and delegate scoped admin permissions with Administrative Units.
* **Step 3: Authentication Methods & SSPR** — Configure MFA, Passwordless/FIDO2 passkeys, and Self-Service Password Reset (SSPR).
* **Step 4: Conditional Access Policies** — Create a break-glass admin exclusion, enforce MFA across cloud apps (starting in Report-only mode), and block legacy authentication.
* **Step 5: Entra ID Protection & App Access** — Simulate risky sign-in policies, register a test application, and review API permissions and user consent settings.

---

## Phase 3: Identity Governance & Lifecycle Management (SC-300) ⏳
*Focus: Implementing least privilege, Just-in-Time access, and automated identity lifecycles.*

* **Step 1: Privileged Identity Management (PIM)** — Assign Marcus as *Eligible* (not Active) for least-privilege roles (e.g., Security Reader) requiring MFA and justification for activation.
* **Step 2: Entitlement Management** — Create catalogs and access packages to bundle group memberships, apps, and roles with self-service request workflows.
* **Step 3: Access Reviews** — Schedule recurring access reviews for privileged roles and dynamic security groups to prevent privilege creep.
* **Step 4: Identity Lifecycle & Offboarding Drill** — Disable a test user in ADUC, verify replication via Cloud Sync, confirm sign-in revocation in Entra ID, and review audit logs.
* **Step 5: Monitoring & Auditing** — Analyze Sign-in logs, Audit logs, and Provisioning logs to validate policy enforcement and build troubleshooting playbooks.

---

## Troubleshooting Notes
* **VirtualBox Clock Drift Quarantine:** Pausing or saving the VM can cause clock skew, breaking TLS and Azure Service Bus authentication (`ServiceBusListener` timeouts) and putting Cloud Sync into *Quarantine*. Sync the VM clock (`Set-Date` or NTP), run `Restart-Service AADConnectProvisioningAgent`, and click **Restart sync** in Entra ID.