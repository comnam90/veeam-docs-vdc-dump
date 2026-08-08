---
title: "Using Veeam Data Cloud Vault with Veeam Backup & Replication"
product: "vdc"
doc_type: "userguide"
source_url: "https://helpcenter.veeam.com/docs/vdc/userguide/vault_vbr_integration.html"
last_updated: "2026"
product_version: ""
---

# Using Veeam Data Cloud Vault with Veeam Backup & Replication


You can use Veeam Data Cloud Vault as a target location for backups created by Veeam Backup & Replication. To do this, you must complete the following steps in Veeam Backup & Replication:

1. Add Veeam Data Cloud Vault as an object storage repository.
2. Configure a backup job targeted at this repository.

During the procedure of adding a storage vault as an object storage repository, you must connect Veeam Backup & Replication with Veeam Data Cloud Vault. This procedure differs depending on the way you work with Veeam Backup & Replication.

* Veeam Backup & Replication console. This scenario is available for all supported Veeam Backup & Replication versions. In this scenario, you must use the Veeam Data Cloud Vault option to launch the New Object Storage Repository wizard, and then follow the steps of the wizard. At the Account step of the wizard, follow the procedure to connect Veeam Backup & Replication with Veeam Data Cloud Vault. For more information, see [Connecting Veeam Data Cloud Vault with Veeam Backup & Replication Using Console](vault_vbr.md).
* Veeam Backup & Replication web UI. This scenario is available starting from Veeam Backup & Replication version 13. In this scenario, you must use the New Veeam Data Cloud Vault wizard. At the Account step of the wizard, follow the procedure to connect Veeam Backup & Replication with Veeam Data Cloud Vault. For more information, see [Connecting Veeam Data Cloud Vault with Veeam Backup & Replication Using Web UI](vault_vbr_web.md).

|  |
| --- |
| Note |
| Starting from version 13.1, Veeam Backup & Replication offers a unified wizard for adding a storage vault as an object storage repository regardless of the Veeam Data Cloud Vault edition: Azure or AWS.  For AWS editions of Veeam Data Cloud Vault and Veeam Backup & Replication versions earlier than 13.1, consider the following. To add a storage vault as an object storage repository in Veeam Backup & Replication, you must use the Amazon S3 option to launch the New Object Storage Repository wizard, and then follow the steps of the wizard. Within this procedure, you do not connect Veeam Data Cloud Vault with Veeam Backup & Replication. To work with object storage repositories of this type, you must use the Veeam Backup & Replication console. For more information, see [Adding AWS Edition Storage Vaults as Amazon S3 Repositories](vault_vbr_aws.md). |

Page updated 2026-07-30
