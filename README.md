# MCA Major Project: Azure Cloud Migration for IT Services Corp

**Project Status:** Execution Phase - Azure Landing Zone Deployment

## Executive Summary & Objectives

This repository contains the complete documentation and PowerShell-based automation for the strategic migration of IT Services Corp's core applications from an on-premises datacenter to **Microsoft Azure (West Europe)**.

The project is driven by the need for **enhanced Business Resilience (DR)**, **elastic Scalability**, and a projected **20%+ reduction in Total Cost of Ownership (TCO)**.

| Component | Strategy | Key Tool/Technology |
| :--- | :--- | :--- |
| **Foundation** | Azure Landing Zone (VNet, Subnets, NSGs) | **PowerShell Az Module** |
| **Core Migration** | Rehost (VMs) and Replatform (SQL DB to Azure SQL MI) | Azure Site Recovery (ASR), Azure DMS |
| **Connectivity** | Hybrid Site-to-Site VPN | Azure VPN Gateway |
| **Governance** | Cost Tagging and Role-Based Access Control (RBAC) | Azure Portal & PowerShell |

## Repository Structure

The project is logically organized into the following directories:

| Directory | Purpose | Key Files/Content |
| :--- | :--- | :--- |
| **`01-Documentation`** | High-level planning, PTT, and academic reports. | `Project_Proposal_PTT.pdf`, `Final_Report_Chapters/` |
| **`02-Architecture`** | Technical blueprints and design decisions. | `Target_Architecture_Diagram.png`, `IP_Plan.md` |
| **`03-PowerShell-Scripts`** | **The entire Azure deployment and configuration codebase.** | `01-Create-Landing-Zone.ps1`, `02-Deploy-Security.ps1` |
| **`04-Migration-Artifacts`** | Records from discovery and testing tools. | `Azure_Migrate_Assessment_Export.csv`, `UAT_Results.xlsx` |

## Getting Started (Deployment Guide)

This project relies exclusively on the **Azure Az PowerShell module** for deployment.

### Prerequisites

1.  Azure Subscription with Contributor rights.
2.  Azure PowerShell Module (`Az`) installed.
3.  Access to the On-Premises environment for hybrid connectivity setup.

### Deployment Sequence

Follow the scripts in the `03-PowerShell-Scripts` folder sequentially to deploy the Azure Landing Zone:

1.  **Authentication:**
    ```powershell
    Connect-AzAccount 
    # Select-AzSubscription -SubscriptionName "Your Subscription Name"
    ```
2.  **Deploy Foundation:** Creates the Resource Group, VNet (10.20.0.0/16), and all subnets.
    ```powershell
    .\03-PowerShell-Scripts\01-Create-Landing-Zone.ps1
    ```
3.  **Deploy Security:** Creates and attaches Network Security Groups (NSGs) to subnets.
    ```powershell
    .\03-PowerShell-Scripts\02-Deploy-Security.ps1
    ```
4.  **Deploy Hybrid Connectivity:** Creates the VPN Gateway and Local Network Gateway.
    ```powershell
    .\03-PowerShell-Scripts\03-Deploy-VPN-Gateway.ps1
    ```

## Important Resources

  * **IP Addressing Scheme:** Refer to **`02-Architecture/IP_Plan.md`** before running any network script to verify the non-overlap with the On-Premises network (192.168.1.0/24).
  * **Verification:** Use the **`Verification-Checklist.md`** in the documentation folder to confirm successful deployment via the Azure Portal.

-----

The next step is to draft the PowerShell script (`02-Deploy-Security.ps1`) to create and associate the Network Security Groups, as outlined in the `README.md` sequence.
