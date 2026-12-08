# OrganizationApiKey

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**KeyId** | **string** | The id of the key. Use it to rename, switch off, delete or read the usage of the key | 
**KeyPreview** | **string** | The first characters of the key, to tell keys apart. Not enough to use it | 
**Name** | **string** | The name given to the key | 
**IsActive** | **bool** | Whether the key works. A key that is switched off is refused until it is switched on again | 
**CreatedAt** | **time.Time** |  | 
**UpdatedAt** | Pointer to **time.Time** |  | [optional] 
**ExpiresAt** | Pointer to **NullableTime** | When the key stops working. Null when it does not expire | [optional] 
**LastUsedAt** | Pointer to **NullableTime** | When the key was last used. Null when it never was | [optional] 
**Scopes** | [**[]ApiKeyScope**](ApiKeyScope.md) | What the key may do. A key with full access holds every scope. The scopes of a key are fixed when it is made | 
**Preset** | **string** | The name the scopes amount to. &#x60;full_access&#x60; is a key that is not limited, &#x60;read_only&#x60; and &#x60;content&#x60; are the ready-made lists, and &#x60;custom&#x60; is any other list | 
**ProjectIds** | **[]string** | The projects the key may use. Null is a key for every project of the workspace (every key made before projects could be chosen). A list is a key for those projects only: what a call with the key may reach is the projects of the person it acts for, narrowed to this list. The list is fixed when the key is made | 
**Origin** | Pointer to **NullableString** | What made the key. &#x60;cli&#x60; is the token the Widgetic CLI is given when a person signs in from a browser (&#x60;widgetic auth login&#x60;); null is a key made by hand | [optional] 
**ClientDescription** | Pointer to **NullableString** | What the program said of itself when it asked for the key (for a &#x60;cli&#x60; key, the computer it runs on). Text for a person to read; null for a key made by hand | [optional] 
**RenewsWhileUsed** | Pointer to **bool** | True when &#x60;expiresAt&#x60; moves forward every time the key is used: the token the CLI is given ends 30 days after it was last used, so the date is a deadline only for a key that is left alone. False for a key made by hand | [optional] 
**AllowedIpRanges** | Pointer to **[]string** | IPv4 or IPv6 addresses or CIDR ranges that may use this key. Empty means every address. Not a secret. | [optional] 

## Methods

### NewOrganizationApiKey

`func NewOrganizationApiKey(keyId string, keyPreview string, name string, isActive bool, createdAt time.Time, scopes []ApiKeyScope, preset string, projectIds []string, ) *OrganizationApiKey`

NewOrganizationApiKey instantiates a new OrganizationApiKey object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrganizationApiKeyWithDefaults

`func NewOrganizationApiKeyWithDefaults() *OrganizationApiKey`

NewOrganizationApiKeyWithDefaults instantiates a new OrganizationApiKey object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKeyId

`func (o *OrganizationApiKey) GetKeyId() string`

GetKeyId returns the KeyId field if non-nil, zero value otherwise.

### GetKeyIdOk

`func (o *OrganizationApiKey) GetKeyIdOk() (*string, bool)`

GetKeyIdOk returns a tuple with the KeyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyId

`func (o *OrganizationApiKey) SetKeyId(v string)`

SetKeyId sets KeyId field to given value.


### GetKeyPreview

`func (o *OrganizationApiKey) GetKeyPreview() string`

GetKeyPreview returns the KeyPreview field if non-nil, zero value otherwise.

### GetKeyPreviewOk

`func (o *OrganizationApiKey) GetKeyPreviewOk() (*string, bool)`

GetKeyPreviewOk returns a tuple with the KeyPreview field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyPreview

`func (o *OrganizationApiKey) SetKeyPreview(v string)`

SetKeyPreview sets KeyPreview field to given value.


### GetName

`func (o *OrganizationApiKey) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *OrganizationApiKey) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *OrganizationApiKey) SetName(v string)`

SetName sets Name field to given value.


### GetIsActive

`func (o *OrganizationApiKey) GetIsActive() bool`

GetIsActive returns the IsActive field if non-nil, zero value otherwise.

### GetIsActiveOk

`func (o *OrganizationApiKey) GetIsActiveOk() (*bool, bool)`

GetIsActiveOk returns a tuple with the IsActive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsActive

`func (o *OrganizationApiKey) SetIsActive(v bool)`

SetIsActive sets IsActive field to given value.


### GetCreatedAt

`func (o *OrganizationApiKey) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *OrganizationApiKey) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *OrganizationApiKey) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *OrganizationApiKey) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *OrganizationApiKey) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *OrganizationApiKey) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *OrganizationApiKey) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetExpiresAt

`func (o *OrganizationApiKey) GetExpiresAt() time.Time`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *OrganizationApiKey) GetExpiresAtOk() (*time.Time, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *OrganizationApiKey) SetExpiresAt(v time.Time)`

SetExpiresAt sets ExpiresAt field to given value.

### HasExpiresAt

`func (o *OrganizationApiKey) HasExpiresAt() bool`

HasExpiresAt returns a boolean if a field has been set.

### SetExpiresAtNil

`func (o *OrganizationApiKey) SetExpiresAtNil(b bool)`

 SetExpiresAtNil sets the value for ExpiresAt to be an explicit nil

### UnsetExpiresAt
`func (o *OrganizationApiKey) UnsetExpiresAt()`

UnsetExpiresAt ensures that no value is present for ExpiresAt, not even an explicit nil
### GetLastUsedAt

`func (o *OrganizationApiKey) GetLastUsedAt() time.Time`

GetLastUsedAt returns the LastUsedAt field if non-nil, zero value otherwise.

### GetLastUsedAtOk

`func (o *OrganizationApiKey) GetLastUsedAtOk() (*time.Time, bool)`

GetLastUsedAtOk returns a tuple with the LastUsedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUsedAt

`func (o *OrganizationApiKey) SetLastUsedAt(v time.Time)`

SetLastUsedAt sets LastUsedAt field to given value.

### HasLastUsedAt

`func (o *OrganizationApiKey) HasLastUsedAt() bool`

HasLastUsedAt returns a boolean if a field has been set.

### SetLastUsedAtNil

`func (o *OrganizationApiKey) SetLastUsedAtNil(b bool)`

 SetLastUsedAtNil sets the value for LastUsedAt to be an explicit nil

### UnsetLastUsedAt
`func (o *OrganizationApiKey) UnsetLastUsedAt()`

UnsetLastUsedAt ensures that no value is present for LastUsedAt, not even an explicit nil
### GetScopes

`func (o *OrganizationApiKey) GetScopes() []ApiKeyScope`

GetScopes returns the Scopes field if non-nil, zero value otherwise.

### GetScopesOk

`func (o *OrganizationApiKey) GetScopesOk() (*[]ApiKeyScope, bool)`

GetScopesOk returns a tuple with the Scopes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScopes

`func (o *OrganizationApiKey) SetScopes(v []ApiKeyScope)`

SetScopes sets Scopes field to given value.


### GetPreset

`func (o *OrganizationApiKey) GetPreset() string`

GetPreset returns the Preset field if non-nil, zero value otherwise.

### GetPresetOk

`func (o *OrganizationApiKey) GetPresetOk() (*string, bool)`

GetPresetOk returns a tuple with the Preset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreset

`func (o *OrganizationApiKey) SetPreset(v string)`

SetPreset sets Preset field to given value.


### GetProjectIds

`func (o *OrganizationApiKey) GetProjectIds() []string`

GetProjectIds returns the ProjectIds field if non-nil, zero value otherwise.

### GetProjectIdsOk

`func (o *OrganizationApiKey) GetProjectIdsOk() (*[]string, bool)`

GetProjectIdsOk returns a tuple with the ProjectIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectIds

`func (o *OrganizationApiKey) SetProjectIds(v []string)`

SetProjectIds sets ProjectIds field to given value.


### SetProjectIdsNil

`func (o *OrganizationApiKey) SetProjectIdsNil(b bool)`

 SetProjectIdsNil sets the value for ProjectIds to be an explicit nil

### UnsetProjectIds
`func (o *OrganizationApiKey) UnsetProjectIds()`

UnsetProjectIds ensures that no value is present for ProjectIds, not even an explicit nil
### GetOrigin

`func (o *OrganizationApiKey) GetOrigin() string`

GetOrigin returns the Origin field if non-nil, zero value otherwise.

### GetOriginOk

`func (o *OrganizationApiKey) GetOriginOk() (*string, bool)`

GetOriginOk returns a tuple with the Origin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrigin

`func (o *OrganizationApiKey) SetOrigin(v string)`

SetOrigin sets Origin field to given value.

### HasOrigin

`func (o *OrganizationApiKey) HasOrigin() bool`

HasOrigin returns a boolean if a field has been set.

### SetOriginNil

`func (o *OrganizationApiKey) SetOriginNil(b bool)`

 SetOriginNil sets the value for Origin to be an explicit nil

### UnsetOrigin
`func (o *OrganizationApiKey) UnsetOrigin()`

UnsetOrigin ensures that no value is present for Origin, not even an explicit nil
### GetClientDescription

`func (o *OrganizationApiKey) GetClientDescription() string`

GetClientDescription returns the ClientDescription field if non-nil, zero value otherwise.

### GetClientDescriptionOk

`func (o *OrganizationApiKey) GetClientDescriptionOk() (*string, bool)`

GetClientDescriptionOk returns a tuple with the ClientDescription field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientDescription

`func (o *OrganizationApiKey) SetClientDescription(v string)`

SetClientDescription sets ClientDescription field to given value.

### HasClientDescription

`func (o *OrganizationApiKey) HasClientDescription() bool`

HasClientDescription returns a boolean if a field has been set.

### SetClientDescriptionNil

`func (o *OrganizationApiKey) SetClientDescriptionNil(b bool)`

 SetClientDescriptionNil sets the value for ClientDescription to be an explicit nil

### UnsetClientDescription
`func (o *OrganizationApiKey) UnsetClientDescription()`

UnsetClientDescription ensures that no value is present for ClientDescription, not even an explicit nil
### GetRenewsWhileUsed

`func (o *OrganizationApiKey) GetRenewsWhileUsed() bool`

GetRenewsWhileUsed returns the RenewsWhileUsed field if non-nil, zero value otherwise.

### GetRenewsWhileUsedOk

`func (o *OrganizationApiKey) GetRenewsWhileUsedOk() (*bool, bool)`

GetRenewsWhileUsedOk returns a tuple with the RenewsWhileUsed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRenewsWhileUsed

`func (o *OrganizationApiKey) SetRenewsWhileUsed(v bool)`

SetRenewsWhileUsed sets RenewsWhileUsed field to given value.

### HasRenewsWhileUsed

`func (o *OrganizationApiKey) HasRenewsWhileUsed() bool`

HasRenewsWhileUsed returns a boolean if a field has been set.

### GetAllowedIpRanges

`func (o *OrganizationApiKey) GetAllowedIpRanges() []string`

GetAllowedIpRanges returns the AllowedIpRanges field if non-nil, zero value otherwise.

### GetAllowedIpRangesOk

`func (o *OrganizationApiKey) GetAllowedIpRangesOk() (*[]string, bool)`

GetAllowedIpRangesOk returns a tuple with the AllowedIpRanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowedIpRanges

`func (o *OrganizationApiKey) SetAllowedIpRanges(v []string)`

SetAllowedIpRanges sets AllowedIpRanges field to given value.

### HasAllowedIpRanges

`func (o *OrganizationApiKey) HasAllowedIpRanges() bool`

HasAllowedIpRanges returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


