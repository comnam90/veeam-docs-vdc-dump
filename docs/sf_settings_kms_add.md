---
title: "Adding AWS KMS Connections"
product: "vdc"
doc_type: "userguide"
source_url: "https://helpcenter.veeam.com/docs/vdc/userguide/sf_settings_kms_add.html"
last_updated: "2026"
product_version: ""
---

# Adding AWS KMS Connections


To encrypt backed-up data using an AWS KMS master key, you must first add an AWS KMS connection. The added KMS connection will be available for all tenants in your Veeam Data Cloud organization that use the same Azure region.

To add a connection to the AWS Key Management service, do the following:

1. On the Salesforce page, click the name of the tenant you want to manage.
2. Select Settings.
3. Select the Cloud Providers tab.
4. Click Add Cloud Provider Connection.
5. In the Add Cloud Provider Connection window, from the Cloud Provider drop-down list, select AWS.
6. From the Connection Type drop-down list, select KMS.
7. In the Access Key ID field, enter the access key ID of the AWS account.
8. In the Secret Access Key field, enter the secret access key of the AWS account.
9. Click Save.

[![Adding AWS KMS Connections](images/sf_settings_kms_add.png)](images/sf_settings_kms_add.png "Adding AWS KMS Connections")

Page updated 2026-07-01
