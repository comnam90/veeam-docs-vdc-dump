---
title: "Step 3. Specify Policy Source"
product: "vdc"
doc_type: "userguide"
source_url: "https://helpcenter.veeam.com/docs/vdc/userguide/azure_backup_create_vm_source.html"
last_updated: "2026"
product_version: ""
---

# Step 3. Specify Policy Source


At the Source step of the wizard, specify an Azure account, region and resources to back up:

1. In the Source section, specify an Azure account that has access to Azure resources that you want to protect with the backup policy.
2. In the Regions section, select regions whose resources you want to protect with the backup policy.

|  |
| --- |
| Note |
| To store backups, Veeam Data Cloud for Microsoft Azure automatically creates a repository in every Azure region whose resources are protected by the backup policy. |

1. In the Resources section, specify virtual machines that you want to protect with the backup policy:

* Select All if you want to protect all virtual machines in the selected region.
* Select Protect the following resources if you want to protect specific virtual machines in the selected region.

1. [For the Protect the following resources option] Specify the following:

1. From the Type drop-down list, choose a selection criteria for the virtual machines that you want to protect. You can select the following options:

* Virtual machines — select this option if you want to protect specific virtual machines.
* Resource Group — select this option if you want to protect all virtual machines from specific resource groups.
* Tag — select this option if you want to protect virtual machines with specific tags.
* Subscription — select this option if you want to protect all virtual machines in the selected Azure subscription.

1. From the Select one or more resources drop-down list, select resources that you want to protect and click Add.

Repeat steps a and b for each virtual machine or group of virtual machines that you want to add to the backup scope.

|  |
| --- |
| tip |
| Resources are synchronized every 24 hours. If you do not see recently added resources in the list, click Rescan to force synchronization. |

If you need to remove a resource from the backup scope, select the resource and click Remove.

[![Specify Policy Source](images/azure_backup_create_vm_source.png)](images/azure_backup_create_vm_source.png "Specify Policy Source")

Page updated 2026-07-28
