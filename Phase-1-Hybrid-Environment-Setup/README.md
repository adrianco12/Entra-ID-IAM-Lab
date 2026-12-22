## Phase 1: Hybrid Environment Setup 
*Goal: Building the on-premises AD DS environment and establishing hybrid identity sync with Microsoft Entra ID.*

* **Step 1: Architecture Overview** — Defined the hybrid topology and explained why I chose the architecture in this lab. 
* **Step 2: Entra ID Tenant and Windows Server Setup** — Provisioned the Entra ID tenant and configured the Windows Server 2022 VM in VirtualBox.
* **Step 3: Promoting to Active Directory Domain Controller** — Installed AD DS and promoted `DC01` to establish the `apex.local` forest and domain.
* **Step 4: Creating Organizational Units and Accounts** — Built the `ApexCorp` OU structure and created test user accounts to simulate existing on-prem data.
* **Step 5: Deploy Entra Cloud Sync (Hybrid Identity)** — Installed the provisioning agent on `DC01` and connected our on-prem AD server to Entra ID. 
