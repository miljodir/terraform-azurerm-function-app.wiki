<!--
Replace this comment with an introduction about the module!
Text and markdown up here will be preserved over time,
while the rest of the wiki page is generated from the release process.
-->

<!-- WARNING: Sections below this comment will be replaced and/or added to automatically. -->

<!-- BEGIN DOCS -->
# Module Location
To use this module in your Terraform, use the below source value.

```hcl
module "main" {
  source = "git@github.com:miljodir/terraform-azurerm-function-app?ref=1.8.0"

  # also any inputs for the module (see below)
}
```

# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.5 |
| <a name="requirement_azurecaf"></a> [azurecaf](#requirement\_azurecaf) | ~> 1.2, >= 1.2.22 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | > 4.0, < 6.0 |

## Providers

No providers.

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_linux_function"></a> [linux\_function](#module\_linux\_function) | ./modules/linux-function | n/a |
| <a name="module_network_vars"></a> [network\_vars](#module\_network\_vars) | git@github.com:miljodir/cp-shared.git//modules/public_nw_ips | public_nw_ips/v1 |
| <a name="module_service_plan"></a> [service\_plan](#module\_service\_plan) | miljodir/app-service-plan/azurerm | ~> 1.0 |
| <a name="module_windows_function"></a> [windows\_function](#module\_windows\_function) | ./modules/windows-function | n/a |

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Resource group name. | `string` | n/a | yes |
| <a name="input_workload"></a> [workload](#input\_workload) | Workload name. | `string` | n/a | yes |
| <a name="input_app_service_environment_id"></a> [app\_service\_environment\_id](#input\_app\_service\_environment\_id) | ID of the App Service Environment to create this Service Plan in. Requires an Isolated SKU. Use one of I1, I2, I3 for azurerm\_app\_service\_environment, or I1v2, I2v2, I3v2 for azurerm\_app\_service\_environment\_v3. | `string` | `null` | no |
| <a name="input_application_insights_custom_name"></a> [application\_insights\_custom\_name](#input\_application\_insights\_custom\_name) | Custom name for application insights deployed with function app. | `string` | `""` | no |
| <a name="input_application_insights_daily_data_cap"></a> [application\_insights\_daily\_data\_cap](#input\_application\_insights\_daily\_data\_cap) | Daily data volume cap (in GB) for Application Insights. | `number` | `null` | no |
| <a name="input_application_insights_daily_data_cap_notifications_enabled"></a> [application\_insights\_daily\_data\_cap\_notifications\_enabled](#input\_application\_insights\_daily\_data\_cap\_notifications\_enabled) | Whether email notifications are enabled when the data volume cap is met. | `bool` | `null` | no |
| <a name="input_application_insights_enabled"></a> [application\_insights\_enabled](#input\_application\_insights\_enabled) | Whether Application Insights should be deployed. | `bool` | `true` | no |
| <a name="input_application_insights_extra_tags"></a> [application\_insights\_extra\_tags](#input\_application\_insights\_extra\_tags) | Extra tags to add to Application Insights. | `map(string)` | `{}` | no |
| <a name="input_application_insights_force_customer_storage_for_profiler"></a> [application\_insights\_force\_customer\_storage\_for\_profiler](#input\_application\_insights\_force\_customer\_storage\_for\_profiler) | Whether to enforce users to create their own Storage Account for profiling in Application Insights. | `bool` | `false` | no |
| <a name="input_application_insights_id"></a> [application\_insights\_id](#input\_application\_insights\_id) | ID of the existing Application Insights to use instead of deploying a new one. | `string` | `null` | no |
| <a name="input_application_insights_internet_ingestion_enabled"></a> [application\_insights\_internet\_ingestion\_enabled](#input\_application\_insights\_internet\_ingestion\_enabled) | Whether ingestion support from Application Insights component over the Public Internet is enabled. | `bool` | `true` | no |
| <a name="input_application_insights_internet_query_enabled"></a> [application\_insights\_internet\_query\_enabled](#input\_application\_insights\_internet\_query\_enabled) | Whether querying support from Application Insights component over the Public Internet is enabled. | `bool` | `true` | no |
| <a name="input_application_insights_ip_masking_enabled"></a> [application\_insights\_ip\_masking\_enabled](#input\_application\_insights\_ip\_masking\_enabled) | Whether IP masking in logs is enabled. | `bool` | `true` | no |
| <a name="input_application_insights_local_authentication_enabled"></a> [application\_insights\_local\_authentication\_enabled](#input\_application\_insights\_local\_authentication\_enabled) | Whether non-Azure AD based authentication is enabled. | `bool` | `true` | no |
| <a name="input_application_insights_log_analytics_workspace_id"></a> [application\_insights\_log\_analytics\_workspace\_id](#input\_application\_insights\_log\_analytics\_workspace\_id) | ID of the Log Analytics Workspace to be used with Application Insights. | `string` | `null` | no |
| <a name="input_application_insights_name_prefix"></a> [application\_insights\_name\_prefix](#input\_application\_insights\_name\_prefix) | Application Insights name prefix. | `string` | `""` | no |
| <a name="input_application_insights_retention"></a> [application\_insights\_retention](#input\_application\_insights\_retention) | Retention period (in days) for logs. | `number` | `90` | no |
| <a name="input_application_insights_sampling_percentage"></a> [application\_insights\_sampling\_percentage](#input\_application\_insights\_sampling\_percentage) | Percentage of data produced by the monitored application sampled for Application Insights telemetry. | `number` | `null` | no |
| <a name="input_application_insights_type"></a> [application\_insights\_type](#input\_application\_insights\_type) | Application Insights type if need to be generated. See documentation https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/application_insights#application_type | `string` | `"web"` | no |
| <a name="input_application_zip_package_path"></a> [application\_zip\_package\_path](#input\_application\_zip\_package\_path) | Local or remote path of a zip package to deploy on the Function App. | `string` | `null` | no |
| <a name="input_authorized_ips"></a> [authorized\_ips](#input\_authorized\_ips) | IPs restriction for Function in CIDR format. See documentation https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/function_app#ip_restriction | `list(string)` | `[]` | no |
| <a name="input_authorized_service_tags"></a> [authorized\_service\_tags](#input\_authorized\_service\_tags) | Service Tags restriction for Function App. See documentation https://www.terraform.io/docs/providers/azurerm/r/function_app.html#ip_restriction | `list(string)` | `[]` | no |
| <a name="input_authorized_subnet_ids"></a> [authorized\_subnet\_ids](#input\_authorized\_subnet\_ids) | Subnets restriction for Function App. See documentation https://www.terraform.io/docs/providers/azurerm/r/function_app.html#ip_restriction | `list(string)` | `[]` | no |
| <a name="input_builtin_logging_enabled"></a> [builtin\_logging\_enabled](#input\_builtin\_logging\_enabled) | Whether built-in logging is enabled. | `bool` | `true` | no |
| <a name="input_client_certificate_enabled"></a> [client\_certificate\_enabled](#input\_client\_certificate\_enabled) | Whether the Function App uses client certificates. | `bool` | `null` | no |
| <a name="input_client_certificate_mode"></a> [client\_certificate\_mode](#input\_client\_certificate\_mode) | The mode of the Function App's client certificates requirement for incoming requests. Possible values are `Required`, `Optional`, and `OptionalInteractiveUser`. | `string` | `null` | no |
| <a name="input_custom_diagnostic_settings_name"></a> [custom\_diagnostic\_settings\_name](#input\_custom\_diagnostic\_settings\_name) | Custom name of the diagnostics settings, name will be 'default' if not set. | `string` | `"default"` | no |
| <a name="input_default_tags_enabled"></a> [default\_tags\_enabled](#input\_default\_tags\_enabled) | Option to enable or disable default tags. | `bool` | `true` | no |
| <a name="input_extra_tags"></a> [extra\_tags](#input\_extra\_tags) | Extra tags to add. | `map(string)` | `{}` | no |
| <a name="input_function_app_application_settings"></a> [function\_app\_application\_settings](#input\_function\_app\_application\_settings) | Function App application settings. | `map(string)` | `{}` | no |
| <a name="input_function_app_application_settings_drift_ignore"></a> [function\_app\_application\_settings\_drift\_ignore](#input\_function\_app\_application\_settings\_drift\_ignore) | Ignore drift from settings manually set. | `bool` | `true` | no |
| <a name="input_function_app_auth_settings_v2"></a> [function\_app\_auth\_settings\_v2](#input\_function\_app\_auth\_settings\_v2) | Authentication Settings V2 for the Function App. Set `auth_enabled` to `true` to configure authentication. | `any` | `{}` | no |
| <a name="input_function_app_custom_name"></a> [function\_app\_custom\_name](#input\_function\_app\_custom\_name) | Custom name for function app. | `string` | `""` | no |
| <a name="input_function_app_extra_tags"></a> [function\_app\_extra\_tags](#input\_function\_app\_extra\_tags) | Extra tags to add to Function App. | `map(string)` | `{}` | no |
| <a name="input_function_app_key_vault_id"></a> [function\_app\_key\_vault\_id](#input\_function\_app\_key\_vault\_id) | ID of the existing key vault to grant read access to the web app identity. | `string` | `null` | no |
| <a name="input_function_app_key_vault_reference_identity_id"></a> [function\_app\_key\_vault\_reference\_identity\_id](#input\_function\_app\_key\_vault\_reference\_identity\_id) | ID of the user-assigned identity used to resolve Key Vault references. The identity must also be assigned to the Function App. | `string` | `null` | no |
| <a name="input_function_app_name_prefix"></a> [function\_app\_name\_prefix](#input\_function\_app\_name\_prefix) | Function App name prefix. | `string` | `""` | no |
| <a name="input_function_app_pe_subnet_id"></a> [function\_app\_pe\_subnet\_id](#input\_function\_app\_pe\_subnet\_id) | value of the subnet to associate the private endpoint with the Function App (Incoming traffic) | `string` | `null` | no |
| <a name="input_function_app_public_network_access_enabled"></a> [function\_app\_public\_network\_access\_enabled](#input\_function\_app\_public\_network\_access\_enabled) | Whether the Function App is accessible from the public internet. | `bool` | `false` | no |
| <a name="input_function_app_site_config"></a> [function\_app\_site\_config](#input\_function\_app\_site\_config) | Site config for Function App. See documentation https://www.terraform.io/docs/providers/azurerm/r/app_service.html#site_config. IP restriction attribute is not managed in this block. | `any` | `{}` | no |
| <a name="input_function_app_sticky_settings"></a> [function\_app\_sticky\_settings](#input\_function\_app\_sticky\_settings) | Lists of connection strings and app settings to prevent from swapping between slots. | <pre>object({<br>    app_setting_names       = optional(list(string))<br>    connection_string_names = optional(list(string))<br>  })</pre> | `null` | no |
| <a name="input_function_app_version"></a> [function\_app\_version](#input\_function\_app\_version) | Version of the function app runtime to use. | `number` | `4` | no |
| <a name="input_function_app_vnet_image_pull_enabled"></a> [function\_app\_vnet\_image\_pull\_enabled](#input\_function\_app\_vnet\_image\_pull\_enabled) | Whether the Function App can pull images from the container registry over the VNet. | `bool` | `false` | no |
| <a name="input_function_app_vnet_integration_subnet_id"></a> [function\_app\_vnet\_integration\_subnet\_id](#input\_function\_app\_vnet\_integration\_subnet\_id) | ID of the subnet to associate with the Function App (Virtual Network integration). | `string` | `null` | no |
| <a name="input_https_only"></a> [https\_only](#input\_https\_only) | Whether HTTPS traffic only is enabled. | `bool` | `true` | no |
| <a name="input_identity_ids"></a> [identity\_ids](#input\_identity\_ids) | User Assigned Identities IDs to add to Function App. Mandatory if type is UserAssigned. | `list(string)` | `null` | no |
| <a name="input_identity_type"></a> [identity\_type](#input\_identity\_type) | Add an Identity (MSI) to the function app. Possible values are SystemAssigned or UserAssigned. | `string` | `"SystemAssigned"` | no |
| <a name="input_ip_restriction_headers"></a> [ip\_restriction\_headers](#input\_ip\_restriction\_headers) | IPs restriction headers for Function. See documentation https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/function_app#headers | `map(list(string))` | `null` | no |
| <a name="input_location"></a> [location](#input\_location) | Azure location for Function App and related resources. | `string` | `"norwayeast"` | no |
| <a name="input_location_short"></a> [location\_short](#input\_location\_short) | Short string for Azure location. | `string` | `"ne1"` | no |
| <a name="input_logs_categories"></a> [logs\_categories](#input\_logs\_categories) | Log categories to send to destinations. | `list(string)` | `null` | no |
| <a name="input_logs_destinations_ids"></a> [logs\_destinations\_ids](#input\_logs\_destinations\_ids) | List of destination resources IDs for logs diagnostic destination.<br>Can be `Storage Account`, `Log Analytics Workspace` and `Event Hub`. No more than one of each can be set.<br>If you want to specify an Azure EventHub to send logs and metrics to, you need to provide a formated string with both the EventHub Namespace authorization send ID and the EventHub name (name of the queue to use in the Namespace) separated by the `|` character. | `list(string)` | `null` | no |
| <a name="input_logs_metrics_categories"></a> [logs\_metrics\_categories](#input\_logs\_metrics\_categories) | Metrics categories to send to destinations. | `list(string)` | `null` | no |
| <a name="input_maximum_elastic_worker_count"></a> [maximum\_elastic\_worker\_count](#input\_maximum\_elastic\_worker\_count) | Maximum number of workers to use in an Elastic SKU Plan. Cannot be set unless using an Elastic SKU. | `number` | `null` | no |
| <a name="input_name_prefix"></a> [name\_prefix](#input\_name\_prefix) | Optional prefix for the generated name. | `string` | `""` | no |
| <a name="input_name_suffix"></a> [name\_suffix](#input\_name\_suffix) | Optional suffix for the generated name. | `string` | `""` | no |
| <a name="input_os_type"></a> [os\_type](#input\_os\_type) | OS type for the Functions to be hosted in the Service Plan. Possible values include `Windows`, `Linux`, and `WindowsContainer`. | `string` | `"Linux"` | no |
| <a name="input_per_site_scaling_enabled"></a> [per\_site\_scaling\_enabled](#input\_per\_site\_scaling\_enabled) | Should per site scaling be enabled on the Service Plan. | `bool` | `false` | no |
| <a name="input_scm_authorized_ips"></a> [scm\_authorized\_ips](#input\_scm\_authorized\_ips) | SCM IPs restriction for Function App. See documentation https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/function_app#scm_ip_restriction | `list(string)` | `[]` | no |
| <a name="input_scm_authorized_service_tags"></a> [scm\_authorized\_service\_tags](#input\_scm\_authorized\_service\_tags) | SCM Service Tags restriction for Function App. See documentation https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/function_app#scm_ip_restriction | `list(string)` | `[]` | no |
| <a name="input_scm_authorized_subnet_ids"></a> [scm\_authorized\_subnet\_ids](#input\_scm\_authorized\_subnet\_ids) | SCM subnets restriction for Function App. See documentation https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/function_app#scm_ip_restriction | `list(string)` | `[]` | no |
| <a name="input_scm_ip_restriction_headers"></a> [scm\_ip\_restriction\_headers](#input\_scm\_ip\_restriction\_headers) | IPs restriction headers for Function App. See documentation https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/function_app#scm_ip_restriction | `map(list(string))` | `null` | no |
| <a name="input_service_plan_custom_name"></a> [service\_plan\_custom\_name](#input\_service\_plan\_custom\_name) | Name of the App Service Plan, generated if not set. | `string` | `""` | no |
| <a name="input_service_plan_extra_tags"></a> [service\_plan\_extra\_tags](#input\_service\_plan\_extra\_tags) | Extra tags to add to Service Plan. | `map(string)` | `{}` | no |
| <a name="input_service_plan_id"></a> [service\_plan\_id](#input\_service\_plan\_id) | ID of the existing Service Plan that hosts the App Service. Leave empty to create a new plan. | `string` | `null` | no |
| <a name="input_skip_identity_role_assignments"></a> [skip\_identity\_role\_assignments](#input\_skip\_identity\_role\_assignments) | Whether to skip the role assignments for the identity. Useful if you want to manage the role assignments yourself or if a managed identity is not yet assigned | `bool` | `false` | no |
| <a name="input_sku_name"></a> [sku\_name](#input\_sku\_name) | The SKU for the Service Plan. Possible values include B1, B2, B3, D1, F1, I1, I2, I3, I1v2, I2v2, I3v2, P1v2, P2v2, P3v2, P1v3, P2v3, P3v3, S1, S2, S3, SHARED, EP1, EP2, EP3, WS1, WS2, WS3, and Y1. | `string` | `"B1"` | no |
| <a name="input_staging_slot_custom_application_settings"></a> [staging\_slot\_custom\_application\_settings](#input\_staging\_slot\_custom\_application\_settings) | Override staging slot with custom application settings. | `map(string)` | `null` | no |
| <a name="input_staging_slot_custom_name"></a> [staging\_slot\_custom\_name](#input\_staging\_slot\_custom\_name) | Custom name of the Function App slot. | `string` | `null` | no |
| <a name="input_staging_slot_enabled"></a> [staging\_slot\_enabled](#input\_staging\_slot\_enabled) | Create a staging slot alongside the Function App for blue/green deployment purposes. | `bool` | `false` | no |
| <a name="input_storage_account_authorized_ips"></a> [storage\_account\_authorized\_ips](#input\_storage\_account\_authorized\_ips) | IPs restrictions for Function Storage Account in CIDR format. | `list(string)` | `[]` | no |
| <a name="input_storage_account_custom_name"></a> [storage\_account\_custom\_name](#input\_storage\_account\_custom\_name) | Custom name of the Storage account to attach to function. | `string` | `null` | no |
| <a name="input_storage_account_enable_advanced_threat_protection"></a> [storage\_account\_enable\_advanced\_threat\_protection](#input\_storage\_account\_enable\_advanced\_threat\_protection) | Whether advanced threat protection is enabled. See documentation: https://docs.microsoft.com/en-us/azure/storage/common/storage-advanced-threat-protection?tabs=azure-portal | `bool` | `false` | no |
| <a name="input_storage_account_enable_https_traffic_only"></a> [storage\_account\_enable\_https\_traffic\_only](#input\_storage\_account\_enable\_https\_traffic\_only) | Whether HTTPS traffic only is enabled for Storage Account. | `bool` | `true` | no |
| <a name="input_storage_account_extra_tags"></a> [storage\_account\_extra\_tags](#input\_storage\_account\_extra\_tags) | Extra tags to add to Storage Account. | `map(string)` | `{}` | no |
| <a name="input_storage_account_id"></a> [storage\_account\_id](#input\_storage\_account\_id) | ID of the existing Storage Account to use. | `string` | `null` | no |
| <a name="input_storage_account_identity_ids"></a> [storage\_account\_identity\_ids](#input\_storage\_account\_identity\_ids) | Specifies a list of User Assigned Managed Identity IDs to be assigned to the Storage Account. | `list(string)` | `null` | no |
| <a name="input_storage_account_identity_type"></a> [storage\_account\_identity\_type](#input\_storage\_account\_identity\_type) | Type of Managed Service Identity that should be configured on the Storage Account. | `string` | `null` | no |
| <a name="input_storage_account_is_hns_enabled"></a> [storage\_account\_is\_hns\_enabled](#input\_storage\_account\_is\_hns\_enabled) | Whether Hierarchical Namespace is enabled for the Storage Account. | `bool` | `false` | no |
| <a name="input_storage_account_kind"></a> [storage\_account\_kind](#input\_storage\_account\_kind) | Storage Account Kind. | `string` | `"StorageV2"` | no |
| <a name="input_storage_account_min_tls_version"></a> [storage\_account\_min\_tls\_version](#input\_storage\_account\_min\_tls\_version) | Storage Account minimal TLS version. | `string` | `"TLS1_2"` | no |
| <a name="input_storage_account_name_prefix"></a> [storage\_account\_name\_prefix](#input\_storage\_account\_name\_prefix) | Storage Account name prefix. | `string` | `""` | no |
| <a name="input_storage_account_network_bypass"></a> [storage\_account\_network\_bypass](#input\_storage\_account\_network\_bypass) | Whether traffic is bypassed for Logging/Metrics/AzureServices. Valid options are any combination of `Logging`, `Metrics`, `AzureServices`, or `None`. | `list(string)` | <pre>[<br>  "None"<br>]</pre> | no |
| <a name="input_storage_account_network_rules_enabled"></a> [storage\_account\_network\_rules\_enabled](#input\_storage\_account\_network\_rules\_enabled) | Whether to enable Storage Account network default rules for functions. | `bool` | `true` | no |
| <a name="input_storage_ip_rules"></a> [storage\_ip\_rules](#input\_storage\_ip\_rules) | IPs restrictions for Storage Account in CIDR format. | `list(string)` | `[]` | no |
| <a name="input_storage_private_endpoints"></a> [storage\_private\_endpoints](#input\_storage\_private\_endpoints) | Private endpoints to create for the Storage Account. | `list(string)` | `[]` | no |
| <a name="input_storage_subnet_id"></a> [storage\_subnet\_id](#input\_storage\_subnet\_id) | ID of the subnet to associate with the Storage Account. | `string` | `null` | no |
| <a name="input_storage_uses_managed_identity"></a> [storage\_uses\_managed\_identity](#input\_storage\_uses\_managed\_identity) | Whether the Function App use Managed Identity to access the Storage Account. **Caution** This disable the storage keys on the Storage Account if created within the module. | `bool` | `false` | no |
| <a name="input_unique"></a> [unique](#input\_unique) | Unique string to ensure uniqueness of resources. | `string` | `null` | no |
| <a name="input_use_caf_naming"></a> [use\_caf\_naming](#input\_use\_caf\_naming) | Use the Azure CAF naming provider to generate default resource name. `custom_name` override this if set. Legacy default name is used if this is set to `false`. | `bool` | `true` | no |
| <a name="input_use_existing_storage_account"></a> [use\_existing\_storage\_account](#input\_use\_existing\_storage\_account) | Whether existing Storage Account should be used instead of creating a new one. | `bool` | `false` | no |
| <a name="input_worker_count"></a> [worker\_count](#input\_worker\_count) | Number of Workers (instances) to be allocated. | `number` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_application_insights_app_id"></a> [application\_insights\_app\_id](#output\_application\_insights\_app\_id) | App ID of the associated Application Insights |
| <a name="output_application_insights_application_type"></a> [application\_insights\_application\_type](#output\_application\_insights\_application\_type) | Application Type of the associated Application Insights |
| <a name="output_application_insights_id"></a> [application\_insights\_id](#output\_application\_insights\_id) | ID of the associated Application Insights |
| <a name="output_application_insights_instrumentation_key"></a> [application\_insights\_instrumentation\_key](#output\_application\_insights\_instrumentation\_key) | Instrumentation key of the associated Application Insights |
| <a name="output_application_insights_name"></a> [application\_insights\_name](#output\_application\_insights\_name) | Name of the associated Application Insights |
| <a name="output_function_app_connection_string"></a> [function\_app\_connection\_string](#output\_function\_app\_connection\_string) | Connection string of the created Function App |
| <a name="output_function_app_default_hostname"></a> [function\_app\_default\_hostname](#output\_function\_app\_default\_hostname) | Default hostname of the created Function App |
| <a name="output_function_app_id"></a> [function\_app\_id](#output\_function\_app\_id) | ID of the created Function App |
| <a name="output_function_app_identity"></a> [function\_app\_identity](#output\_function\_app\_identity) | Identity block output of the Function App |
| <a name="output_function_app_name"></a> [function\_app\_name](#output\_function\_app\_name) | Name of the created Function App |
| <a name="output_function_app_outbound_ip_addresses"></a> [function\_app\_outbound\_ip\_addresses](#output\_function\_app\_outbound\_ip\_addresses) | Outbound IP adresses of the created Function App |
| <a name="output_function_app_possible_outbound_ip_addresses"></a> [function\_app\_possible\_outbound\_ip\_addresses](#output\_function\_app\_possible\_outbound\_ip\_addresses) | All possible outbound IP adresses of the created Function App |
| <a name="output_function_app_slot_default_hostname"></a> [function\_app\_slot\_default\_hostname](#output\_function\_app\_slot\_default\_hostname) | Default hostname of the Function App slot |
| <a name="output_function_app_slot_identity"></a> [function\_app\_slot\_identity](#output\_function\_app\_slot\_identity) | Identity block output of the Function App slot |
| <a name="output_function_app_slot_name"></a> [function\_app\_slot\_name](#output\_function\_app\_slot\_name) | Name of the Function App slot |
| <a name="output_linux_function_app"></a> [linux\_function\_app](#output\_linux\_function\_app) | Linux Function App output object if Linux is chosen. Please refer to `./modules/linux-function/README.md` |
| <a name="output_os_type"></a> [os\_type](#output\_os\_type) | The OS type for the Functions to be hosted in this plan. |
| <a name="output_service_plan_id"></a> [service\_plan\_id](#output\_service\_plan\_id) | ID of the created Service Plan |
| <a name="output_storage_account_id"></a> [storage\_account\_id](#output\_storage\_account\_id) | ID of the associated Storage Account, empty if connection string provided |
| <a name="output_storage_account_name"></a> [storage\_account\_name](#output\_storage\_account\_name) | Name of the associated Storage Account, empty if connection string provided |
| <a name="output_storage_account_primary_access_key"></a> [storage\_account\_primary\_access\_key](#output\_storage\_account\_primary\_access\_key) | Primary connection string of the associated Storage Account, empty if connection string provided |
| <a name="output_storage_account_primary_connection_string"></a> [storage\_account\_primary\_connection\_string](#output\_storage\_account\_primary\_connection\_string) | Primary connection string of the associated Storage Account, empty if connection string provided |
| <a name="output_storage_account_secondary_access_key"></a> [storage\_account\_secondary\_access\_key](#output\_storage\_account\_secondary\_access\_key) | Secondary connection string of the associated Storage Account, empty if connection string provided |
| <a name="output_storage_account_secondary_connection_string"></a> [storage\_account\_secondary\_connection\_string](#output\_storage\_account\_secondary\_connection\_string) | Secondary connection string of the associated Storage Account, empty if connection string provided |
| <a name="output_windows_function_app"></a> [windows\_function\_app](#output\_windows\_function\_app) | Windows Function App output object if Windows is chosen. Please refer to `./modules/windows-function/README.md` |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## 1.8.0 (2026-08-18)
* PR [#26](https://github.com/miljodir/terraform-azurerm-function-app/pull/26) - feat: integrate upstream Function App authentication

```
Add opt-in Authentication Settings V2 and user-assigned Key Vault reference identity support for Linux and Windows Function Apps.
```

## 1.7.1 (2026-07-30)
* PR [#23](https://github.com/miljodir/terraform-azurerm-function-app/pull/23) - Fix breaking changes for app insights resource

```
Fix breaking changes for app insights resource in azurerm 5.x
```

## 1.7.0 (2026-07-29)
* PR [#22](https://github.com/miljodir/terraform-azurerm-function-app/pull/22) - Multi-repo update: support azurerm 5.0

```
Upgrades the module's constraints to work with azurerm 5.0
Fixes breaking changes in the upgrade (if any)
```

## 1.5.3 (2025-04-03)
* PR [#19](https://github.com/miljodir/terraform-azurerm-function-app/pull/19) - TLS1.3 regardless of environment

```
- **Use tls 1.3 minimum regardless of environment**
```

## 1.5.2 (2025-03-03)
* PR [#18](https://github.com/miljodir/terraform-azurerm-function-app/pull/18) - Minimum TLS 1.3 outside prod

```
- **TLS: use 1.3 in test envs**
```

## 1.5.0 (2025-02-04)
* PR [#16](https://github.com/miljodir/terraform-azurerm-function-app/pull/16) - removes dns record from module

```
removes dns record from module
```

## 1.4.0 (2025-01-28)
* PR [#13](https://github.com/miljodir/terraform-azurerm-function-app/pull/13) - Ensure resources prefixed "d-" get automatic openings

```
This will require whoever is running terraform init to also have access to the repository containing the IPs which are to be whitelisted.
The idea is that resources prefixed "d-" get some automatic firewall openings from certain public IPs.
```

## 1.3.2 (2025-01-28)
* PR [#14](https://github.com/miljodir/terraform-azurerm-function-app/pull/14) - Support vnet settings for ASE function apps

```
This attribute seems to be required set to true for function apps in app service environments
```

## 1.3.1 (2025-01-15)
* PR [#12](https://github.com/miljodir/terraform-azurerm-function-app/pull/12) - ignore changes to private_dns_zone_group

```
ignore changes to private_dns_zone_group in private endpoint resources
```

## 1.2.1 (2024-09-02)
* PR [#11](https://github.com/miljodir/terraform-azurerm-function-app/pull/11) - Ensure terraform uses azurerm 4.0 provider

```
support azurerm 4.0
```

## 0.0.3 (2023-12-04)
* PR [#4](https://github.com/miljodir/terraform-azurerm-function-app/pull/4) - Add more default vars

```
Set some default values in root module
```

## 0.0.2 (2023-12-04)
* PR [#3](https://github.com/miljodir/terraform-azurerm-function-app/pull/3) - Tweak

```
Fix dns provider inputs
Add default vars
```

## 0.0.1 (2023-12-04)
* PR [#2](https://github.com/miljodir/terraform-azurerm-function-app/pull/2) - Trigger initial tagging wf

```
Dummy commit to trigger initial tag of module for further testing.
```