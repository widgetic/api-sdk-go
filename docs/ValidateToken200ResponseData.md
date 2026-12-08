# ValidateToken200ResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Valid** | Pointer to **bool** |  | [optional] 
**TokenType** | Pointer to **string** |  | [optional] 
**Scopes** | Pointer to **[]string** |  | [optional] 
**UserId** | Pointer to **string** |  | [optional] 
**ExpiresAt** | Pointer to **NullableTime** | When the credential stops working. An API key made with an expiry reports it; a key that was made with none reports null, as does a signed-in session. A key that renews while it is used (the token the CLI is given when a person signs in from a browser, &#x60;renewsWhileUsed&#x60;) reports the expiry it has now, and every day it is used moves it forward, so it is reached only by a key that is left alone. | [optional] 
**RenewsWhileUsed** | Pointer to **bool** | True for a key whose expiry moves forward every time it is used (the CLI&#39;s token: it ends 30 days after it was last used), so a program that shows &#x60;expiresAt&#x60; can say that the date is not a deadline for a key that is in use. False for every other credential. | [optional] 
**Workspace** | Pointer to [**NullableValidateToken200ResponseDataWorkspace**](ValidateToken200ResponseDataWorkspace.md) |  | [optional] 
**Projects** | Pointer to [**[]ValidateToken200ResponseDataProjectsInner**](ValidateToken200ResponseDataProjectsInner.md) | The projects the credential is limited to, in the order they were chosen. Null for a credential that is not limited to projects: it reaches every project its person may use. | [optional] 

## Methods

### NewValidateToken200ResponseData

`func NewValidateToken200ResponseData() *ValidateToken200ResponseData`

NewValidateToken200ResponseData instantiates a new ValidateToken200ResponseData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewValidateToken200ResponseDataWithDefaults

`func NewValidateToken200ResponseDataWithDefaults() *ValidateToken200ResponseData`

NewValidateToken200ResponseDataWithDefaults instantiates a new ValidateToken200ResponseData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValid

`func (o *ValidateToken200ResponseData) GetValid() bool`

GetValid returns the Valid field if non-nil, zero value otherwise.

### GetValidOk

`func (o *ValidateToken200ResponseData) GetValidOk() (*bool, bool)`

GetValidOk returns a tuple with the Valid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValid

`func (o *ValidateToken200ResponseData) SetValid(v bool)`

SetValid sets Valid field to given value.

### HasValid

`func (o *ValidateToken200ResponseData) HasValid() bool`

HasValid returns a boolean if a field has been set.

### GetTokenType

`func (o *ValidateToken200ResponseData) GetTokenType() string`

GetTokenType returns the TokenType field if non-nil, zero value otherwise.

### GetTokenTypeOk

`func (o *ValidateToken200ResponseData) GetTokenTypeOk() (*string, bool)`

GetTokenTypeOk returns a tuple with the TokenType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTokenType

`func (o *ValidateToken200ResponseData) SetTokenType(v string)`

SetTokenType sets TokenType field to given value.

### HasTokenType

`func (o *ValidateToken200ResponseData) HasTokenType() bool`

HasTokenType returns a boolean if a field has been set.

### GetScopes

`func (o *ValidateToken200ResponseData) GetScopes() []string`

GetScopes returns the Scopes field if non-nil, zero value otherwise.

### GetScopesOk

`func (o *ValidateToken200ResponseData) GetScopesOk() (*[]string, bool)`

GetScopesOk returns a tuple with the Scopes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScopes

`func (o *ValidateToken200ResponseData) SetScopes(v []string)`

SetScopes sets Scopes field to given value.

### HasScopes

`func (o *ValidateToken200ResponseData) HasScopes() bool`

HasScopes returns a boolean if a field has been set.

### GetUserId

`func (o *ValidateToken200ResponseData) GetUserId() string`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *ValidateToken200ResponseData) GetUserIdOk() (*string, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *ValidateToken200ResponseData) SetUserId(v string)`

SetUserId sets UserId field to given value.

### HasUserId

`func (o *ValidateToken200ResponseData) HasUserId() bool`

HasUserId returns a boolean if a field has been set.

### GetExpiresAt

`func (o *ValidateToken200ResponseData) GetExpiresAt() time.Time`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *ValidateToken200ResponseData) GetExpiresAtOk() (*time.Time, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *ValidateToken200ResponseData) SetExpiresAt(v time.Time)`

SetExpiresAt sets ExpiresAt field to given value.

### HasExpiresAt

`func (o *ValidateToken200ResponseData) HasExpiresAt() bool`

HasExpiresAt returns a boolean if a field has been set.

### SetExpiresAtNil

`func (o *ValidateToken200ResponseData) SetExpiresAtNil(b bool)`

 SetExpiresAtNil sets the value for ExpiresAt to be an explicit nil

### UnsetExpiresAt
`func (o *ValidateToken200ResponseData) UnsetExpiresAt()`

UnsetExpiresAt ensures that no value is present for ExpiresAt, not even an explicit nil
### GetRenewsWhileUsed

`func (o *ValidateToken200ResponseData) GetRenewsWhileUsed() bool`

GetRenewsWhileUsed returns the RenewsWhileUsed field if non-nil, zero value otherwise.

### GetRenewsWhileUsedOk

`func (o *ValidateToken200ResponseData) GetRenewsWhileUsedOk() (*bool, bool)`

GetRenewsWhileUsedOk returns a tuple with the RenewsWhileUsed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRenewsWhileUsed

`func (o *ValidateToken200ResponseData) SetRenewsWhileUsed(v bool)`

SetRenewsWhileUsed sets RenewsWhileUsed field to given value.

### HasRenewsWhileUsed

`func (o *ValidateToken200ResponseData) HasRenewsWhileUsed() bool`

HasRenewsWhileUsed returns a boolean if a field has been set.

### GetWorkspace

`func (o *ValidateToken200ResponseData) GetWorkspace() ValidateToken200ResponseDataWorkspace`

GetWorkspace returns the Workspace field if non-nil, zero value otherwise.

### GetWorkspaceOk

`func (o *ValidateToken200ResponseData) GetWorkspaceOk() (*ValidateToken200ResponseDataWorkspace, bool)`

GetWorkspaceOk returns a tuple with the Workspace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkspace

`func (o *ValidateToken200ResponseData) SetWorkspace(v ValidateToken200ResponseDataWorkspace)`

SetWorkspace sets Workspace field to given value.

### HasWorkspace

`func (o *ValidateToken200ResponseData) HasWorkspace() bool`

HasWorkspace returns a boolean if a field has been set.

### SetWorkspaceNil

`func (o *ValidateToken200ResponseData) SetWorkspaceNil(b bool)`

 SetWorkspaceNil sets the value for Workspace to be an explicit nil

### UnsetWorkspace
`func (o *ValidateToken200ResponseData) UnsetWorkspace()`

UnsetWorkspace ensures that no value is present for Workspace, not even an explicit nil
### GetProjects

`func (o *ValidateToken200ResponseData) GetProjects() []ValidateToken200ResponseDataProjectsInner`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *ValidateToken200ResponseData) GetProjectsOk() (*[]ValidateToken200ResponseDataProjectsInner, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *ValidateToken200ResponseData) SetProjects(v []ValidateToken200ResponseDataProjectsInner)`

SetProjects sets Projects field to given value.

### HasProjects

`func (o *ValidateToken200ResponseData) HasProjects() bool`

HasProjects returns a boolean if a field has been set.

### SetProjectsNil

`func (o *ValidateToken200ResponseData) SetProjectsNil(b bool)`

 SetProjectsNil sets the value for Projects to be an explicit nil

### UnsetProjects
`func (o *ValidateToken200ResponseData) UnsetProjects()`

UnsetProjects ensures that no value is present for Projects, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


