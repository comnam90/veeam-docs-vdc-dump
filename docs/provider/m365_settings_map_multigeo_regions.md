---
title: "Mapping Multi-Geo Regions"
product: "vdc"
doc_type: "provider"
source_url: "https://helpcenter.veeam.com/docs/vdc/provider/m365_settings_map_multigeo_regions.html"
last_updated: "2026"
product_version: ""
---

# Mapping Multi-Geo Regions


Veeam Data Cloud for Microsoft 365 allows you to modify the region mapping for your Microsoft 365 multi-geo tenants.

To change the region for a multi-geo tenant, do the following:

1. On the Microsoft 365 page, click the name of the tenant you want to manage.
2. Select Settings.
3. Go to the Multi-Geo mapping tab.

[![Mapping Multi-Geo Regions](images/m365_settings_mapping_multi_geo.webp)](images/m365_settings_mapping_multi_geo.webp "Mapping Multi-Geo Regions")

1. From the Default Storage Region drop-down, you can change the default storage region where objects with no assigned or missing region will be backed up.
2. In the Mapping section, you can see all the available regions and the tenants you mapped to them when you added the the multi-geo tenancy in Veeam Data Cloud. Select the region you want to change under the correct tenant.
3. Click Save. The change may take up to 24 hours.

Page updated 2026-05-11
