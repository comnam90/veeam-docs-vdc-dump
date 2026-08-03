---
title: "Editing Veeam Service Account"
product: "vdc"
doc_type: "userguide"
source_url: "https://helpcenter.veeam.com/docs/vdc/userguide/azure_settings_accounts_service_edit.html"
last_updated: "2026"
product_version: ""
---

# Editing Veeam Service Account


You can edit the Veeam service account settings to:

* Allow Veeam Data Cloud for Microsoft Azure to access additional subscriptions in your Azure tenant and protect their resources.
* Remove subscriptions from the Veeam Data Cloud for Microsoft Azure protection scope.
* Update Veeam service account permissions if they become outdated — for example, when a newly introduced feature requires additional permissions.

To edit the Veeam service account settings, perform the following steps:

1. On the Veeam Service Account tab, click Edit.

Veeam Data Cloud for Microsoft Azure will launch the Edit Account wizard.

[![Editing Veeam Service Account](images/azure_settings_accounts_service_view_edit.webp)](images/azure_settings_accounts_service_view_edit.webp)

1. At the Connection step of the wizard, you must allow Veeam Data Cloud for Microsoft Azure to access your Azure tenant. To do this, click Authorize and log in to your Microsoft account.

Make sure to use the credentials of the user account that has the Application Administrator or a more privileged role. For more information about the Application Administrator role, see [Microsoft documentation](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference#application-administrator).

|  |
| --- |
| Important |
| To add a subscription to the Veeam Data Cloud protection scope, the account you use for authorization also must have the following permissions at the subscription level:   * Microsoft.Authorization/roleDefinitions/read * Microsoft.Authorization/roleDefinitions/write * Microsoft.Authorization/roleAssignments/read * Microsoft.Authorization/roleAssignments/write * Microsoft.Resources/subscriptions/resourceGroups/read   For more information about permissions in Azure, see [Microsoft documentation](https://learn.microsoft.com/en-us/azure/role-based-access-control/resource-provider-operations). |

[![Editing Veeam Service Account](images/azure_settings_accounts_service_view_edit_auth.webp)](images/azure_settings_accounts_service_view_edit_auth.webp)

1. If you want to update permissions for an existing subscription, at the Scope step of the wizard, click Next.

If you are adding a new subscription to the protection scope of Veeam Data Cloud for Microsoft Azure, at the Scope step of the wizard, do the following:

1. In the Subscriptions to protect field, click the subscription link.
2. In the Subscriptions window, select the subscription that you want to add to the protection scope, and click Apply.

|  |
| --- |
| Note |
| You can remove a subscription from the Veeam Data Cloud for Microsoft Azure protection scope. To do this, clear the check box next to the subscription and click Apply. |

[![Editing Veeam Service Account](images/azure_settings_accounts_service_view_edit_sub.webp)](images/azure_settings_accounts_service_view_edit_sub.webp)

1. At the Permission Check step of the wizard, add any missing permissions to Veeam Data Cloud.

|  |
| --- |
| Note |
| If you are adding a new subscription, you do not need to take any action at the Permission Check step of the wizard. The role assignment of the Veeam service account is configured automatically. |

To add missing permissions for an existing subscription, perform the following steps:

1. Select the subscription for which you want to grant the missing permissions to Veeam Data Cloud, and click Configure role.

[![Editing Veeam Service Account](images/azure_settings_accounts_service_view_edit_grant.webp)](images/azure_settings_accounts_service_view_edit_grant.webp)

1. In the Grant Azure Subscription Permissions window, do the following:

1. In the Assigned Role field, select the Veeam service account whose permissions you want to update.
2. Review the list of the required permissions and click Apply.

[![Editing Veeam Service Account](images/azure_settings_accounts_service_view_edit_apply.webp)](images/azure_settings_accounts_service_view_edit_apply.webp)

1. At the Summary step of the wizard, click Finish to apply the updated permissions to the Veeam service account.

[![Editing Veeam Service Account](images/azure_settings_accounts_service_view_edit_summary.webp)](images/azure_settings_accounts_service_view_edit_summary.webp)

Page updated 2026-07-28
