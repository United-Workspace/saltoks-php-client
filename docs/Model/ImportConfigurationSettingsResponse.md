# # ImportConfigurationSettingsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**processingFlavor** | [**\SaltoKS\Model\ImportProcessingFlavor**](ImportProcessingFlavor.md) |  | [optional]
**periodCron** | **string** | Cron expression controlling how often the SFTP source is polled for new files. Null when the import only runs on demand. | [optional]
**sftpAddress** | **string** | Hostname of the SFTP server. | [optional]
**sftpUser** | **string** | Username used to authenticate against the SFTP server. | [optional]
**hostKeyFingerprint** | **string** | SHA256 fingerprint of the SFTP server host key. Null when it has not been configured yet. | [optional]
**remoteDirectory** | **string** | Directory on the SFTP server to read files from. Null means the home directory of the user. | [optional]
**files** | [**\SaltoKS\Model\SftpFileDefinitionResponse[]**](SftpFileDefinitionResponse.md) | The files every delivery consists of. Empty when they have not been configured yet. | [optional]
**authMethod** | [**\SaltoKS\Model\SftpAuthMethod**](SftpAuthMethod.md) |  | [optional]
**defaultProductRoleCode** | **string** | Product role code assigned to users that don&#39;t match any entry in Cws.Api.Import.Web.Endpoints.ImportConfigurations.Responses.ImportConfigurationSettingsResponse.RolesMappings. | [optional]
**rolesMappings** | [**\SaltoKS\Model\RoleMappingResponse[]**](RoleMappingResponse.md) | Maps external role codes from the source file to product role codes. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
