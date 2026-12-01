# # SiteProfileEmailRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **string** | Email. Used to uniquely identify the profile within the site | [optional]
**skipUserNotifications** | **bool** | Indicates if the user, if created, should receive IDS notification | [optional]
**invitedByIdentityId** | **string** | Optional. Identity ID of the user who invited the site profile being added to the site.   When Cws.Api.Profiles.Web.Endpoints.SiteProfiles.Requests.SiteProfileEmailRequest.SkipUserNotifications is false,  the invitation is sent in the inviting user&#39;s locale. If no inviting user can be resolved,  or that user has no locale configured, &#x60;en-US&#x60; is used.  When Cws.Api.Profiles.Web.Endpoints.SiteProfiles.Requests.SiteProfileEmailRequest.SkipUserNotifications is true,  no invitation is sent and this value affects attribution only. The inviting identity is resolved in the following order of precedence; the first value found is used: (1) The identity ID from the authorised request token. (2) The &#x60;CLP-Identity-Id&#x60; request header. (3) This property. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
