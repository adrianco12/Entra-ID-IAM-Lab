## Phase 1: Hybrid Environment Setup
*Goal: Building the on-premises AD DS environment and establishing hybrid identity sync with Microsoft Entra ID.*

* **Step 1: [Architecture Overview](1-Architecture_Overview.pdf)** — Defined the hybrid topology and explained why I chose the architecture in this lab. 
* **Step 2: [Entra ID Tenant and Windows Server Setup](2-Entra_ID_and_Windows_Server_Setup.pdf)** — Provisioned the Entra ID tenant and configured the Windows Server 2022 VM in VirtualBox.
* **Step 3: [Promoting to Active Directory Domain Controller](3-Promoting_to_AD_Domain_Controller.pdf)** — Installed AD DS and promoted `DC01` to establish the `apex.local` forest and domain.
* **Step 4: [Creating Organizational Units and Accounts](4-Creating_OUs_and_Accounts.pdf)** — Built the `ApexCorp` OU structure and created test user accounts to simulate existing on-prem data.
* **Step 5: [Deploy Entra Cloud Sync](5-Deploy_Entra_Cloud_Sync.pdf)** — Installed the provisioning agent on `DC01` and connected our on-prem AD server to Entra ID. 
