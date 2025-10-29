#  MCA Major Project: Azure Cloud Migration for IT Services Corp

## 🎯 Project Goal
This repository contains the full documentation, Infrastructure as Code (IaC), and scripts for the end-to-end cloud migration of 'IT Services Corp' from an on-premises datacenter to Microsoft Azure. The goal is to achieve enhanced **Scalability, Security, and Cost Efficiency** through a hybrid Rehost/Replatform strategy.

## 💡 Strategic Summary
| Aspect | Detail | Key Technology |
| :--- | :--- | :--- |
| **Strategy** | Hybrid: Rehost VMs (IaaS), Replatform SQL Server (PaaS). | Azure Site Recovery (ASR), Azure DMS |
| **Architecture** | Azure Landing Zone (VNet/Subnets, NSGs, Key Vault). | Azure Virtual Network, Azure Firewall |
| **Automation** | Infrastructure and Configuration as Code. | Terraform (or ARM/Bicep), PowerShell |
| **Framework** | Aligned with the **Microsoft Cloud Adoption Framework (CAF)**. | Azure Policy, Azure Monitor |

## 📂 Repository Structure Navigation
* **Detailed Plan:** See the full strategy and business case in the **01-Documentation** folder.
* **Architecture Blueprint:** Network and Identity diagrams are available in **02-Architecture**.
* **Codebase:** All Terraform/ARM files are in **03-IaC-Azure**.

## 🛠️ How to Deploy (Quick Start)
1.  **Prerequisites:** Ensure you have Azure CLI and Terraform/Bicep installed.
2.  **Authentication:** Run `az login`.
3.  **Deploy Landing Zone:** Navigate to `/03-IaC-Azure/landing-zone/` and run the necessary IaC commands.
