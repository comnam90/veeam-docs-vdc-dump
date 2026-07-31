---
title: "Adding Microsoft Azure Blob Storage Connections"
product: "vdc"
doc_type: "userguide"
source_url: "https://helpcenter.veeam.com/docs/vdc/userguide/sf_configuring_object_storage_azure_add.html"
last_updated: "2026"
product_version: ""
---

# Adding Microsoft Azure Blob Storage Connections


To import backups that are stored in Microsoft Azure Blob Storage, you must first add a connection to it. The connection allows Veeam Data Cloud to access the container where the backup files reside. After you add the connection, it appears in the Cloud Provider list when you start a data import job. For details, see [Importing Backups](sf_backup_import.md).

To add a Microsoft Azure Blob Storage connection, do the following:

1. On the Salesforce page, click the name of the tenant you want to manage.
2. Select Settings.
3. Select the Cloud Providers tab.
4. Click Add Cloud Provider Connection.
5. In the Add Cloud Provider Connection window, from the Cloud Provider drop-down list, select Azure.
6. From the Connection Type drop-down list, select Blob Storage.
7. In the Account field, enter the name of the Azure storage account.
8. In the Access Key field, enter the access key of the storage account.
9. In the Container Name field, enter the name of the container where the backup files are stored.
10. Click Save.

Veeam Data Cloud verifies the connection details and saves the connection only if the details are valid.

[![Adding Microsoft Azure Blob Storage Connection](images/sf_configuring_object_storage_azure_add.webp)](images/sf_configuring_object_storage_azure_add.webp "Adding Microsoft Azure Blob Storage Connection")

Page updated 2026-06-30
