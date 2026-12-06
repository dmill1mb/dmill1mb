# Demarcus Miller | Cloud Engineer |

I'm a person who believes infrastructure work only matters if someone else can understand it. My focus is building practical, real-world Azure environments — then documenting them in a way that speaks to engineers *and* the business stakeholders who need to know why it matters.

Below are eleven labs. The newest six are cloud engineering labs: hosting, a two-tier network, managed databases and secrets, infrastructure as code, governance, and a migration from AWS to Azure. Underneath them are five labs on identity and access: how accounts are created, moved, synced to the cloud, restricted and secured.

## 🛠️ Tech Stack

`Azure` `AWS` `Terraform` `Azure Migrate` `Azure Storage` `Azure SQL Database` `Azure Key Vault` `Azure Policy` `Azure RBAC` `Azure CLI` `Windows Server` `Active Directory` `Microsoft Entra ID` `Entra Cloud Sync` `Group Policy` `NTFS / SMB` `PowerShell` `Linux` `Wireshark` `Splunk` `ServiceNow` `Nessus`

## 📂 Featured Projects

**Newest: cloud engineering**

### 🌐 Lab 1 — Hosting a Static Website in Azure
A one-page website served straight from an Azure storage account, with no web server to build or patch. Checked from the browser and PowerShell, then everything deleted and confirmed gone.

🔗 [View Repository →](https://github.com/dmill1mb/azure-static-website-lab)

### 🧱 Lab 2 — Secure Two-Tier Web Application
A web server in a public subnet and a database server in a private subnet with no public address, with network security group rules deciding who can reach the database. Built, then checked.

🔗 [View Repository →](https://github.com/dmill1mb/azure-2-tier-web-lab)

### 🔑 Lab 3 — Modernizing to PaaS and Securing Secrets (builds on Lab 2)
Replaces the self-managed database server from Lab 2 with Azure SQL Database, then stores the password in Azure Key Vault so the web server reads it with its own identity and no password sits in code.

🔗 [View Repository →](https://github.com/dmill1mb/Modernize-to-SQL-PaaS)

### 🏗️ Lab 4 — Infrastructure as Code with Terraform
Terraform deploys a resource group, a virtual network and a subnet, adds a network security group to the running environment, and tears everything down with one command.

🔗 [View Repository →](https://github.com/dmill1mb/Infrastructure-as-Code-with-Terraform)

### 🧭 Lab 5 — Governance and Security Hardening
Three controls on one resource group: a Reader role so a junior developer can look but not touch, a policy that blocks expensive virtual machine sizes, and a budget.

🔗 [View Repository →](https://github.com/dmill1mb/Governance-and-Security-Hardening)

### ☁️ Lab 6 — Moving an AWS EC2 Server to Azure with Azure Migrate
Assessment, replication, a test copy and a cutover, with a check that the name, accounts and firewall rules arrive intact, then teardown of both clouds in order.

🔗 [View Repository →](https://github.com/dmill1mb/AWS-to-Azure-Migration)

---

**Identity and access**

### 🗂️ Lab 1 — Identity Lifecycle on Active Directory
One domain controller and twenty users, taken through joiners, movers, leavers and an audit against least privilege. Every script runs from outside with a dry-run switch.

🔗 [View Repository →](https://github.com/dmill1mb/azure-iam-lifecycle-lab)

### ☁️ Lab 2 — Entra Cloud Sync (builds on Lab 1)
Copies the active users from Lab 1 to Microsoft Entra ID on the free tier, scoped by OU. A synced user is forced to register for MFA, and the lab shows that Remote Desktop to the domain controller still asks for none.

🔗 [View Repository →](https://github.com/dmill1mb/entra-cloud-sync-lab)

### 🔒 Lab 3 — Azure RBAC Access Control
Three identities, three roles, one virtual machine, deployed with Terraform and tested by signing in as each identity.

🔗 [View Repository →](https://github.com/dmill1mb/azure-rbac-access-control-lab)

### 📁 Lab 4 — NTFS File Server
Active Directory, NTFS permissions and SMB file services on Azure, deployed with Terraform and configured with PowerShell.

🔗 [View Repository →](https://github.com/dmill1mb/Azure-ntfs-file-server-lab)

### 📲 Lab 5 — Entra ID MFA
Multi-factor authentication on the free Entra ID tier: registration, number matching, sign-in and audit logs, revoking sessions and a passkey.

🔗 [View Repository →](https://github.com/dmill1mb/azure-entra-mfa-lab)

## 📫 Let's Connect

📄 Resume: [Demarcus Miller Resume (PDF)](https://github.com/user-attachments/files/31583126/Demarcus.Miller.Resume.1.pdf)

💼 LinkedIn: [www.linkedin.com/in/miller-demarcus](https://www.linkedin.com/in/miller-demarcus)

📱 Phone: (501) 502-3477

✉️ Email: [millersdemarcus@gmail.com](mailto:millersdemarcus@gmail.com)
