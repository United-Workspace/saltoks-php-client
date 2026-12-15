# # SftpFileDefinitionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **string** | Identifies the file to the processing flavor, e.g. \&quot;users\&quot;. Lower case letters, digits, &#39;-&#39; and &#39;_&#39;. |
**pattern** | **string** | File name with a single token holding a fixed-width date format, optionally with a time, e.g. \&quot;USERS_{yyyyMMdd}\&quot; or \&quot;USERS_{yyyyMMdd_HHmmss}.txt\&quot;. Matched case-insensitively; extensions such as \&quot;.txt.gpg\&quot; may follow. |
**directory** | **string** | Directory of the file, relative to the remote directory, e.g. \&quot;users\&quot;. When omitted, the file is read from the remote directory itself. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
