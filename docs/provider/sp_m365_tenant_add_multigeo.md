---
title: "Adding Multi-Geo Microsoft 365 Tenants"
product: "vdc"
doc_type: "provider"
source_url: "https://helpcenter.veeam.com/docs/vdc/provider/sp_m365_tenant_add_multigeo.html"
last_updated: "2026"
product_version: ""
---

# Adding Multi-Geo Microsoft 365 Tenants


To start protecting Microsoft 365 multi-geo tenant data, you must add the Microsoft 365 multi-geo tenant to Veeam Data Cloud.

Consider the following:

* Before you start adding the multi-geo tenant, check [Considerations and Limitations](m365_considerations_limitations.md).
* Veeam Data Cloud supports multi-geo tenants for Flex backup policies.

To add a Microsoft 365 multi-geo tenant, do the following:

1. Launch the Add Microsoft 365 Tenant wizard:

1. Click Microsoft 365 on the left to open the list of Microsoft 365 tenants.
2. Click Add Tenant.
3. On the Add Microsoft 365 Tenant page, from the Subscription drop-down list, select a subscription of the customer for which you want to create a tenant.

If the necessary subscription is not in the list, request a new subscription in VCSP Pulse. For details, see [Requesting Subscriptions](sp_subscriptions_request.md).

1. Select Direct Onboarding.
2. Click Next. Veeam Data Cloud will launch the Add Microsoft 365 Tenant wizard.

[![Launching Add Microsoft 365 Tenant Wizard](images/sp_m365_tenant_add_launch.webp)](images/sp_m365_tenant_add_launch.webp "Launching Add Microsoft 365 Tenant Wizard")

1. Choose how you want to connect Veeam Data Cloud to the Microsoft multi-geo tenancy:

* Auto Connection. Select this option if you want to automatically connect Veeam Data Cloud to the Microsoft multi-geo tenancy. This option is recommended and selected by default. Follow the [Automatic Connection Steps](#automatic) instructions to proceed.
* Manual Connection. Select this option if you want to manually connect Veeam Data Cloud to the Microsoft multi-geo tenancy. Follow the [Manual Connection Steps](#manually) instructions to proceed.

[![Adding Multi-Geo Microsoft 365 Tenant](images/sp_m365_tenant_add_multigeo_connection.webp)](images/sp_m365_tenant_add_multigeo_connection.webp "Adding Multi-Geo Microsoft 365 Tenant")

Automatic Connection Steps

|  |
| --- |
| note |
| To perform the steps successfully, you must use a Microsoft 365 Global Admin account. |

If you choose to automatically connect Veeam Data Cloud to your Microsoft 365 multi-geo tenancy (recommended), do the following:

1. In the Choose the type of Flex connection section, select Auto Connection.
2. Click Sign in with Microsoft.

Alternatively, if you do not want to sign in on behalf of your customer, you can send the customer a sign-in link. Click Copy Invite Link and share the link with your customer. Instruct the customer to open the link in a browser and authenticate with their account as described in steps 3 and 4. After the customer completes the authentication process, proceed to step 5.

[![Adding Mutli-Geo Microsoft 365 Tenant](images/sp_m365_tenant_add_multigeo_signin.webp)](images/sp_m365_tenant_add_multigeo_signin.webp "Adding Mutli-Geo Microsoft 365 Tenant")

1. In the Microsoft authentication window, select the Microsoft account under which you want to authenticate against Microsoft 365. The account must have the Microsoft 365 Global Admin permissions.
2. Accept the required permissions.
3. Return to Veeam Data Cloud and specify the multi-geo tenant settings:

1. In the Tenant Name field, specify a name for the new tenant.
2. From the Storage Region drop-down list, select a Microsoft Azure region where the backup infrastructure and storage will be provisioned.

For information on supported Microsoft Azure regions, see [Backup Storage Regions](m365_region_availability.md).

1. In the Retention Period section, set the number of Years or Days for the retention period of your backups, or select Unlimited to keep the backups for 99 years.

Once you set the retention period, you cannot reduce it. For more information, see [Backup Retention](m365_data_backup.md#retention).

1. In the Select the service you want to protect section, make sure to select only the services that are available in the Microsoft 365 tenant that you are connecting to.

Veeam Data Cloud sets the first tenant you add as the default storage region where objects that do not have assigned regions will be backed up.

[![Adding Mutli-Geo Microsoft 365 Tenant](images/m365_tenant_add_multigeo_settings.webp)](images/m365_tenant_add_multigeo_settings.webp "Adding Mutli-Geo Microsoft 365 Tenant")

1. To add more tenants, repeat step 5 and click Add for each new tenant.

To remove any of the added tenants, click the delete icon next to the tenant.

1. To change the default storage region to a different tenant, click Set as Default on that tenant.
2. Once you add all the tenants you want to add, click Next.

[![Adding Mutli-Geo Microsoft 365 Tenant](images/m365_tenant_add_multigeo_next.webp)](images/m365_tenant_add_multigeo_next.webp "Adding Mutli-Geo Microsoft 365 Tenant")

1. In the Mapping section, map your location data to storage regions for each tenant. You can also change the default storage region from the Default Storage Region drop-down list.

[![Adding Mutli-Geo Microsoft 365 Tenant](images/m365_tenant_add_multigeo_mapping.webp)](images/m365_tenant_add_multigeo_mapping.webp "Adding Mutli-Geo Microsoft 365 Tenant")

1. Click Create Tenant.
2. Once the tenants are provisioned, you can [create backup policies](m365_backup_create_flex.md) for each tenant and [modify the region mapping](m365_settings_map_multigeo_regions.md).

Manual Connection Steps

If you choose to manually connect Veeam Data Cloud to the multi-geo Microsoft 365 tenancy, do the following:

1. In Microsoft Entra ID, do the following:

1. Create a new App Registration.
2. Assign the [required permissions](m365_permissions.md) to the new application registration.
3. Create and assign a certificate to the application.

X.509 compatible certificates from a trusted CA (Certificate Authority) and self-signed certificates are supported. For more information, see [this Microsoft article](https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials?tabs=certificate).

1. Export the certificate to a PFX file. You will use this file at step 4-c of this procedure.
2. On the overview page of the application, copy the Application (client) ID value.

1. In Veeam Data Cloud for Microsoft 365, in the Choose the type of Flex connection section, select Manual Connection.
2. Specify the following:

1. In the User Account Email field, type the email address of a Microsoft 365 user account that belongs to your multi-geo Microsoft 365 tenant.
2. In the App Registration ID field, type the Application (client) ID value that you copied during the application registration in Microsoft Entra ID.
3. In the App Certificate field, click Browse and select the PFX certificate file that you exported from Microsoft Entra ID.
4. In the Certificate Password field, only type the password if you have exported the certificate with password protection enabled.

[![Manually Adding Microsoft 365 Tenant](images/m365_tenant_add_connect_manually.webp)](images/m365_tenant_add_connect_manually.webp "Manually Adding Microsoft 365 Tenant")

1. Click Connect.
2. Specify the multi-geo tenant settings:

1. In the Tenant Name field, specify a name for the new tenant.
2. From the Storage Region drop-down list, select a Microsoft Azure region where the backup infrastructure and storage will be provisioned.

For information on supported Microsoft Azure regions, see [Backup Storage Regions](m365_region_availability.md).

1. In the Retention Period section, set the number of Years or Days for the retention period of your backups, or select Unlimited to keep the backups for 99 years.

Once you set the retention period, you cannot reduce it. For more information, see [Backup Retention](m365_data_backup.md#retention).

1. In the Select the service you want to protect section, make sure to select only the services that are available in the Microsoft 365 tenant that you are connecting to.

Veeam Data Cloud sets the first tenant you add as the default storage region where objects that do not have assigned regions will be backed up.

[![Adding Mutli-Geo Microsoft 365 Tenant](images/m365_tenant_add_multigeo_settings.webp)](images/m365_tenant_add_multigeo_settings.webp "Adding Mutli-Geo Microsoft 365 Tenant")

1. To add more tenants, repeat step 5 and click Add for each new tenant.
2. To change the default storage region to a different tenant, click Set as Default on that tenant.
3. Once you add all the tenants you want to add, click Next.

[![Adding Mutli-Geo Microsoft 365 Tenant](images/m365_tenant_add_multigeo_next.webp)](images/m365_tenant_add_multigeo_next.webp "Adding Mutli-Geo Microsoft 365 Tenant")

1. In the Mapping section, map your location data to storage regions for each tenant. You can also change the default storage region from the Default Storage Region drop-down list.

[![Adding Mutli-Geo Microsoft 365 Tenant](images/m365_tenant_add_multigeo_mapping.webp)](images/m365_tenant_add_multigeo_mapping.webp "Adding Mutli-Geo Microsoft 365 Tenant")

1. Click Create Tenant.
2. Once the tenants are provisioned, you can [create backup policies](m365_backup_create_flex.md) for each tenant and [modify the region mapping](m365_settings_map_multigeo_regions.md).

|  |
| --- |
| tip |
| To ensure the manual connection is successful, confirm the following:   * You created an application registration in your Microsoft Entra ID and not an Enterprise application. * The manually created app registration is within the correct tenant ID. For more information, see [this Microsoft article](https://learn.microsoft.com/en-us/sharepoint/find-your-office-365-tenant-id). * You assigned all the required permissions to the application registration and ensured that all required permissions are consented to. For more information, see [this Microsoft article](https://learn.microsoft.com/en-us/entra/identity-platform/application-consent-experience). |

Page updated 2026-07-17
