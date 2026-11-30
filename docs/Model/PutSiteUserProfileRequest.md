# # PutSiteUserProfileRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**firstName** | **string** | First Name. Ignored if the profile has a completed profile | [optional]
**lastName** | **string** | Last Name. Ignored if the profile has a completed profile | [optional]
**email** | **string** | Email. Used to uniquely identify the profile within the site | [optional]
**alias** | **string** | Alias | [optional]
**phone** | **string** | Phone number. Ignored if the profile already exists | [optional]
**skipUserNotifications** | **bool** | Indicates if the user, if created, should receive IDS notification | [optional]
**expiresAt** | **\DateTime** | Site Profile Expiration Date   Sets expiration date for the Site Profile.  After which the profile might get blocked, unsubscribed, lose access, etc, depending on the product | [optional]
**invitedByIdentityId** | **string** | Optional. Identity ID of the user who invited the site profile being added to the site.   When Cws.Api.Profiles.Web.Endpoints.SiteProfiles.Requests.PutSiteUserProfileRequest.SkipUserNotifications is false,  the invitation is sent in the inviting user&#39;s locale. If no inviting user can be resolved,  or that user has no locale configured, &#x60;en-US&#x60; is used.  When Cws.Api.Profiles.Web.Endpoints.SiteProfiles.Requests.PutSiteUserProfileRequest.SkipUserNotifications is true,  no invitation is sent and this value affects attribution only. The inviting identity is resolved in the following order of precedence; the first value found is used: (1) The identity ID from the authorised request token. (2) The &#x60;CLP-Identity-Id&#x60; request header. (3) This property. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
