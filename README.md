# Active Directory and Microsoft Entra ID Hybrid Identity Lab

## Project Overview

This project demonstrates a hands-on lab for connecting an on-premises Active Directory environment running on Windows Server with Microsoft Entra ID using **Microsoft Entra Cloud Sync**.

The lab focused on configuring the directory environment, setting up synchronisation, and verifying that a user created in the on-premises environment appeared in Microsoft Entra ID.

## Objectives

- Set up a Windows Server virtual machine for an Active Directory lab.
- Configure an on-premises Active Directory environment.
- Create and configure a Microsoft Entra ID environment.
- Configure directory synchronisation using Microsoft Entra Cloud Sync.
- Verify that a synchronised user appeared in Microsoft Entra ID.
- Document the configuration and verification process.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualisation platform | Fusion |
| Server operating system | Windows Server 2025 |
| On-premises directory | Active Directory Domain Services |
| Cloud identity platform | Microsoft Entra ID |
| Synchronisation method | Microsoft Entra Cloud Sync |
| Verification | Confirmed a synchronised user appeared in Microsoft Entra ID |

## Implementation Steps

### 1. On-Premises Active Directory Configuration
After installing Windows Server and promoting it to a Domain Controller for the local domain **`jimidorcas.local`**, I created a custom Organizational Unit (OU) structure (`JD LTD` containing `Staff` and `Groups`) to organize domain objects and prepare them for scoped cloud synchronization.

![Active Directory Users and Computers showing jimidorcas.local and JD LTD OU](screenshots/ad-ou-structure.jpg)

---

### 2. Microsoft Entra ID Role Assignment
In the Microsoft Entra admin center, I verified that the administrative account held the **Hybrid Identity Administrator** role, which is required to register the provisioning agent and manage directory synchronization.

![Microsoft Entra ID Assigned Roles showing Hybrid Identity Administrator](screenshots/entra-hybrid-role.heic)

---

### 3. Configuring Microsoft Entra Cloud Sync
Next, I downloaded and installed the **Microsoft Entra Provisioning Agent** on the Domain Controller and linked it to my Microsoft Entra tenant and the `jimidorcas.local` Active Directory domain. Once registered, I scoped the Cloud Sync configuration in the Entra portal to synchronize the **`JD LTD`** OU.

![Microsoft Entra Provisioning Agent Configuration Wizard](screenshots/Entra%20setup1.PNG)

---

## Verification

To confirm hybrid identity synchronization was working end-to-end, I created a test user (**Jane Doe**) inside the on-premises **`Staff`** OU and triggered a sync cycle. Within minutes, the user appeared in the **Microsoft Entra ID > Users** blade as a synced directory object.

![Microsoft Entra ID Users blade showing synced user Jane Doe](screenshots/entra-verified-user.heic)

---

## Troubleshooting & Lessons Learned

* **Pivoting from Entra Connect Sync to Entra Cloud Sync:** I initially attempted to configure directory synchronization using **Microsoft Entra Connect Sync** (the traditional on-premises sync engine), but encountered installation and configuration issues in the lab environment.
* **Resolution:** I switched to **Microsoft Entra Cloud Sync**, which uses a lightweight provisioning agent on the Domain Controller while keeping sync orchestration in the cloud. This resolved the setup issues and cleanly synchronized the targeted `JD LTD` Organizational Unit to Microsoft Entra ID.
