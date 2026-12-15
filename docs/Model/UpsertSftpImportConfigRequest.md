# # UpsertSftpImportConfigRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**processingFlavor** | [**\SaltoKS\Model\ImportProcessingFlavor**](ImportProcessingFlavor.md) |  |
**periodCron** | **string** | Cron expression controlling how often the SFTP source is polled for new files. Omit when the import only runs on demand. | [optional]
**sftpAddress** | **string** | Hostname of the SFTP server. |
**sftpUser** | **string** | Username used to authenticate against the SFTP server. |
**hostKeyFingerprint** | **string** | SHA256 fingerprint of the SFTP server host key, as printed by &#x60;ssh-keygen -lf&#x60; (e.g. \&quot;SHA256:...\&quot;). Connections to a server presenting a different host key are refused. |
**remoteDirectory** | **string** | Directory on the SFTP server to read files from. When omitted, the home directory of the user is used. | [optional]
**files** | [**\SaltoKS\Model\SftpFileDefinitionRequest[]**](SftpFileDefinitionRequest.md) | The files every delivery consists of. All patterns use the same date format, the date identifies the delivery. |
**defaultProductRoleCode** | **string** | Product role code assigned to users that don&#39;t match any entry in Cws.Api.Import.Web.Endpoints.ImportConfigurations.Requests.UpsertSftpImportConfigRequest.RolesMappings. When neither this nor a matching role mapping is set, the user is skipped during import. | [optional]
**rolesMappings** | [**\SaltoKS\Model\RoleMappingRequest[]**](RoleMappingRequest.md) | Maps external role codes from the source file to product role codes. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
