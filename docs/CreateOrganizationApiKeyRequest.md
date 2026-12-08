# CreateOrganizationApiKeyRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name for the API key | 
**ExpiresAt** | Pointer to **time.Time** | Optional expiration date, as a date and time in the future with a zone | [optional] 
**Preset** | Pointer to **string** | A ready-made list of scopes. &#x60;read_only&#x60; looks at everything the workspace holds and changes nothing. &#x60;content&#x60; builds and manages widgets and compositions and runs the AI, and touches no billing, no people and no partners. &#x60;full_access&#x60; is the same as sending neither &#x60;preset&#x60; nor &#x60;scopes&#x60;. Send either &#x60;preset&#x60; or &#x60;scopes&#x60;, not both | [optional] 
**Scopes** | Pointer to [**[]ApiKeyScope**](ApiKeyScope.md) | What the key may do, when a preset is not enough. Naming a write scope includes its read scope, and a list that holds every scope is a key with full access. Send either &#x60;scopes&#x60; or &#x60;preset&#x60;, not both | [optional] 
**ProjectIds** | Pointer to **[]string** | The projects the key is made for: standard projects of this workspace, at most 50. Leave it out for a key for every project. An empty list and &#x60;null&#x60; are refused, so a key that was meant to be narrow is never made for every project by mistake | [optional] 

## Methods

### NewCreateOrganizationApiKeyRequest

`func NewCreateOrganizationApiKeyRequest(name string, ) *CreateOrganizationApiKeyRequest`

NewCreateOrganizationApiKeyRequest instantiates a new CreateOrganizationApiKeyRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateOrganizationApiKeyRequestWithDefaults

`func NewCreateOrganizationApiKeyRequestWithDefaults() *CreateOrganizationApiKeyRequest`

NewCreateOrganizationApiKeyRequestWithDefaults instantiates a new CreateOrganizationApiKeyRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateOrganizationApiKeyRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateOrganizationApiKeyRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateOrganizationApiKeyRequest) SetName(v string)`

SetName sets Name field to given value.


### GetExpiresAt

`func (o *CreateOrganizationApiKeyRequest) GetExpiresAt() time.Time`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *CreateOrganizationApiKeyRequest) GetExpiresAtOk() (*time.Time, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *CreateOrganizationApiKeyRequest) SetExpiresAt(v time.Time)`

SetExpiresAt sets ExpiresAt field to given value.

### HasExpiresAt

`func (o *CreateOrganizationApiKeyRequest) HasExpiresAt() bool`

HasExpiresAt returns a boolean if a field has been set.

### GetPreset

`func (o *CreateOrganizationApiKeyRequest) GetPreset() string`

GetPreset returns the Preset field if non-nil, zero value otherwise.

### GetPresetOk

`func (o *CreateOrganizationApiKeyRequest) GetPresetOk() (*string, bool)`

GetPresetOk returns a tuple with the Preset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreset

`func (o *CreateOrganizationApiKeyRequest) SetPreset(v string)`

SetPreset sets Preset field to given value.

### HasPreset

`func (o *CreateOrganizationApiKeyRequest) HasPreset() bool`

HasPreset returns a boolean if a field has been set.

### GetScopes

`func (o *CreateOrganizationApiKeyRequest) GetScopes() []ApiKeyScope`

GetScopes returns the Scopes field if non-nil, zero value otherwise.

### GetScopesOk

`func (o *CreateOrganizationApiKeyRequest) GetScopesOk() (*[]ApiKeyScope, bool)`

GetScopesOk returns a tuple with the Scopes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScopes

`func (o *CreateOrganizationApiKeyRequest) SetScopes(v []ApiKeyScope)`

SetScopes sets Scopes field to given value.

### HasScopes

`func (o *CreateOrganizationApiKeyRequest) HasScopes() bool`

HasScopes returns a boolean if a field has been set.

### GetProjectIds

`func (o *CreateOrganizationApiKeyRequest) GetProjectIds() []string`

GetProjectIds returns the ProjectIds field if non-nil, zero value otherwise.

### GetProjectIdsOk

`func (o *CreateOrganizationApiKeyRequest) GetProjectIdsOk() (*[]string, bool)`

GetProjectIdsOk returns a tuple with the ProjectIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectIds

`func (o *CreateOrganizationApiKeyRequest) SetProjectIds(v []string)`

SetProjectIds sets ProjectIds field to given value.

### HasProjectIds

`func (o *CreateOrganizationApiKeyRequest) HasProjectIds() bool`

HasProjectIds returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


