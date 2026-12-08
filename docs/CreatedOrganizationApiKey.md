# CreatedOrganizationApiKey

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **string** | The secret. Send it as a bearer token, in the &#x60;Authorization&#x60; header. Shown once. It starts with &#x60;wdg_org_&#x60;, or with &#x60;wgt_prt_&#x60; when the workspace is a partner&#39;s home | 
**KeyId** | **string** | The id of the key | 
**KeyPreview** | **string** |  | 
**Name** | **string** |  | 
**IsActive** | **bool** |  | 
**CreatedAt** | **time.Time** |  | 
**UpdatedAt** | Pointer to **time.Time** |  | [optional] 
**ExpiresAt** | Pointer to **NullableTime** |  | [optional] 
**LastUsedAt** | Pointer to **NullableTime** |  | [optional] 
**Scopes** | [**[]ApiKeyScope**](ApiKeyScope.md) | What the key may do. A key made without scopes holds every scope | 
**Preset** | **string** | The name the scopes amount to | 
**ProjectIds** | **[]string** | The projects the key was made for. Null is a key for every project of the workspace | 
**Origin** | Pointer to **NullableString** | What made the key. &#x60;cli&#x60; is the token the Widgetic CLI is given when a person signs in from a browser (&#x60;widgetic auth login&#x60;); null is a key made by hand | [optional] 
**ClientDescription** | Pointer to **NullableString** | What the program said of itself when it asked for the key (for a &#x60;cli&#x60; key, the computer it runs on). Text for a person to read; null for a key made by hand | [optional] 
**RenewsWhileUsed** | Pointer to **bool** | True when &#x60;expiresAt&#x60; moves forward every time the key is used: the token the CLI is given ends 30 days after it was last used, so the date is a deadline only for a key that is left alone. False for a key made by hand | [optional] 

## Methods

### NewCreatedOrganizationApiKey

`func NewCreatedOrganizationApiKey(key string, keyId string, keyPreview string, name string, isActive bool, createdAt time.Time, scopes []ApiKeyScope, preset string, projectIds []string, ) *CreatedOrganizationApiKey`

NewCreatedOrganizationApiKey instantiates a new CreatedOrganizationApiKey object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreatedOrganizationApiKeyWithDefaults

`func NewCreatedOrganizationApiKeyWithDefaults() *CreatedOrganizationApiKey`

NewCreatedOrganizationApiKeyWithDefaults instantiates a new CreatedOrganizationApiKey object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *CreatedOrganizationApiKey) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *CreatedOrganizationApiKey) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *CreatedOrganizationApiKey) SetKey(v string)`

SetKey sets Key field to given value.


### GetKeyId

`func (o *CreatedOrganizationApiKey) GetKeyId() string`

GetKeyId returns the KeyId field if non-nil, zero value otherwise.

### GetKeyIdOk

`func (o *CreatedOrganizationApiKey) GetKeyIdOk() (*string, bool)`

GetKeyIdOk returns a tuple with the KeyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyId

`func (o *CreatedOrganizationApiKey) SetKeyId(v string)`

SetKeyId sets KeyId field to given value.


### GetKeyPreview

`func (o *CreatedOrganizationApiKey) GetKeyPreview() string`

GetKeyPreview returns the KeyPreview field if non-nil, zero value otherwise.

### GetKeyPreviewOk

`func (o *CreatedOrganizationApiKey) GetKeyPreviewOk() (*string, bool)`

GetKeyPreviewOk returns a tuple with the KeyPreview field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyPreview

`func (o *CreatedOrganizationApiKey) SetKeyPreview(v string)`

SetKeyPreview sets KeyPreview field to given value.


### GetName

`func (o *CreatedOrganizationApiKey) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreatedOrganizationApiKey) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreatedOrganizationApiKey) SetName(v string)`

SetName sets Name field to given value.


### GetIsActive

`func (o *CreatedOrganizationApiKey) GetIsActive() bool`

GetIsActive returns the IsActive field if non-nil, zero value otherwise.

### GetIsActiveOk

`func (o *CreatedOrganizationApiKey) GetIsActiveOk() (*bool, bool)`

GetIsActiveOk returns a tuple with the IsActive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsActive

`func (o *CreatedOrganizationApiKey) SetIsActive(v bool)`

SetIsActive sets IsActive field to given value.


### GetCreatedAt

`func (o *CreatedOrganizationApiKey) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CreatedOrganizationApiKey) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CreatedOrganizationApiKey) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *CreatedOrganizationApiKey) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *CreatedOrganizationApiKey) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *CreatedOrganizationApiKey) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *CreatedOrganizationApiKey) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetExpiresAt

`func (o *CreatedOrganizationApiKey) GetExpiresAt() time.Time`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *CreatedOrganizationApiKey) GetExpiresAtOk() (*time.Time, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *CreatedOrganizationApiKey) SetExpiresAt(v time.Time)`

SetExpiresAt sets ExpiresAt field to given value.

### HasExpiresAt

`func (o *CreatedOrganizationApiKey) HasExpiresAt() bool`

HasExpiresAt returns a boolean if a field has been set.

### SetExpiresAtNil

`func (o *CreatedOrganizationApiKey) SetExpiresAtNil(b bool)`

 SetExpiresAtNil sets the value for ExpiresAt to be an explicit nil

### UnsetExpiresAt
`func (o *CreatedOrganizationApiKey) UnsetExpiresAt()`

UnsetExpiresAt ensures that no value is present for ExpiresAt, not even an explicit nil
### GetLastUsedAt

`func (o *CreatedOrganizationApiKey) GetLastUsedAt() time.Time`

GetLastUsedAt returns the LastUsedAt field if non-nil, zero value otherwise.

### GetLastUsedAtOk

`func (o *CreatedOrganizationApiKey) GetLastUsedAtOk() (*time.Time, bool)`

GetLastUsedAtOk returns a tuple with the LastUsedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUsedAt

`func (o *CreatedOrganizationApiKey) SetLastUsedAt(v time.Time)`

SetLastUsedAt sets LastUsedAt field to given value.

### HasLastUsedAt

`func (o *CreatedOrganizationApiKey) HasLastUsedAt() bool`

HasLastUsedAt returns a boolean if a field has been set.

### SetLastUsedAtNil

`func (o *CreatedOrganizationApiKey) SetLastUsedAtNil(b bool)`

 SetLastUsedAtNil sets the value for LastUsedAt to be an explicit nil

### UnsetLastUsedAt
`func (o *CreatedOrganizationApiKey) UnsetLastUsedAt()`

UnsetLastUsedAt ensures that no value is present for LastUsedAt, not even an explicit nil
### GetScopes

`func (o *CreatedOrganizationApiKey) GetScopes() []ApiKeyScope`

GetScopes returns the Scopes field if non-nil, zero value otherwise.

### GetScopesOk

`func (o *CreatedOrganizationApiKey) GetScopesOk() (*[]ApiKeyScope, bool)`

GetScopesOk returns a tuple with the Scopes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScopes

`func (o *CreatedOrganizationApiKey) SetScopes(v []ApiKeyScope)`

SetScopes sets Scopes field to given value.


### GetPreset

`func (o *CreatedOrganizationApiKey) GetPreset() string`

GetPreset returns the Preset field if non-nil, zero value otherwise.

### GetPresetOk

`func (o *CreatedOrganizationApiKey) GetPresetOk() (*string, bool)`

GetPresetOk returns a tuple with the Preset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreset

`func (o *CreatedOrganizationApiKey) SetPreset(v string)`

SetPreset sets Preset field to given value.


### GetProjectIds

`func (o *CreatedOrganizationApiKey) GetProjectIds() []string`

GetProjectIds returns the ProjectIds field if non-nil, zero value otherwise.

### GetProjectIdsOk

`func (o *CreatedOrganizationApiKey) GetProjectIdsOk() (*[]string, bool)`

GetProjectIdsOk returns a tuple with the ProjectIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectIds

`func (o *CreatedOrganizationApiKey) SetProjectIds(v []string)`

SetProjectIds sets ProjectIds field to given value.


### SetProjectIdsNil

`func (o *CreatedOrganizationApiKey) SetProjectIdsNil(b bool)`

 SetProjectIdsNil sets the value for ProjectIds to be an explicit nil

### UnsetProjectIds
`func (o *CreatedOrganizationApiKey) UnsetProjectIds()`

UnsetProjectIds ensures that no value is present for ProjectIds, not even an explicit nil
### GetOrigin

`func (o *CreatedOrganizationApiKey) GetOrigin() string`

GetOrigin returns the Origin field if non-nil, zero value otherwise.

### GetOriginOk

`func (o *CreatedOrganizationApiKey) GetOriginOk() (*string, bool)`

GetOriginOk returns a tuple with the Origin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrigin

`func (o *CreatedOrganizationApiKey) SetOrigin(v string)`

SetOrigin sets Origin field to given value.

### HasOrigin

`func (o *CreatedOrganizationApiKey) HasOrigin() bool`

HasOrigin returns a boolean if a field has been set.

### SetOriginNil

`func (o *CreatedOrganizationApiKey) SetOriginNil(b bool)`

 SetOriginNil sets the value for Origin to be an explicit nil

### UnsetOrigin
`func (o *CreatedOrganizationApiKey) UnsetOrigin()`

UnsetOrigin ensures that no value is present for Origin, not even an explicit nil
### GetClientDescription

`func (o *CreatedOrganizationApiKey) GetClientDescription() string`

GetClientDescription returns the ClientDescription field if non-nil, zero value otherwise.

### GetClientDescriptionOk

`func (o *CreatedOrganizationApiKey) GetClientDescriptionOk() (*string, bool)`

GetClientDescriptionOk returns a tuple with the ClientDescription field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientDescription

`func (o *CreatedOrganizationApiKey) SetClientDescription(v string)`

SetClientDescription sets ClientDescription field to given value.

### HasClientDescription

`func (o *CreatedOrganizationApiKey) HasClientDescription() bool`

HasClientDescription returns a boolean if a field has been set.

### SetClientDescriptionNil

`func (o *CreatedOrganizationApiKey) SetClientDescriptionNil(b bool)`

 SetClientDescriptionNil sets the value for ClientDescription to be an explicit nil

### UnsetClientDescription
`func (o *CreatedOrganizationApiKey) UnsetClientDescription()`

UnsetClientDescription ensures that no value is present for ClientDescription, not even an explicit nil
### GetRenewsWhileUsed

`func (o *CreatedOrganizationApiKey) GetRenewsWhileUsed() bool`

GetRenewsWhileUsed returns the RenewsWhileUsed field if non-nil, zero value otherwise.

### GetRenewsWhileUsedOk

`func (o *CreatedOrganizationApiKey) GetRenewsWhileUsedOk() (*bool, bool)`

GetRenewsWhileUsedOk returns a tuple with the RenewsWhileUsed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRenewsWhileUsed

`func (o *CreatedOrganizationApiKey) SetRenewsWhileUsed(v bool)`

SetRenewsWhileUsed sets RenewsWhileUsed field to given value.

### HasRenewsWhileUsed

`func (o *CreatedOrganizationApiKey) HasRenewsWhileUsed() bool`

HasRenewsWhileUsed returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


