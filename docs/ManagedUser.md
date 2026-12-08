# ManagedUser

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier for the managed user | 
**ManagerId** | **string** | ID of the user who manages this managed user | 
**ExternalId** | **string** | Your own identifier for the managed user. Unique among the managed users you manage (two different partners may use the same value). | 
**Metadata** | Pointer to **map[string]interface{}** | Additional metadata for the managed user | [optional] 
**IsActive** | Pointer to **NullableBool** | Whether new compositions, widgets and uploads can be filed under this managed user. &#x60;false&#x60; means it has been switched off (&#x60;updateManagedUser&#x60; with &#x60;is_active: false&#x60;): what it already has stays, and filing anything new under it answers &#x60;409 MANAGED_USER_INACTIVE&#x60;. A record from before the switch existed may answer &#x60;null&#x60;, which counts as on.  | [optional] 
**CreatedAt** | **time.Time** | Timestamp when the managed user was created | 
**UpdatedAt** | **time.Time** | Timestamp when the managed user was last updated | 
**ProjectId** | Pointer to **NullableString** | The managed user&#39;s own project: the hidden project, in your partner workspace, where everything this user makes is filed (its widgets, compositions, files, A/B tests, translations and workflows). It is made with the user, is never listed among your projects, and is opened from the Managed users tab of the dashboard. &#x60;null&#x60; for a user that has none yet (its partner has no workspace for it); absent when it could not be read (read again).  | [optional] 
**LastActivityAt** | Pointer to **time.Time** | The last time something was filed under this managed user (a widget, an embed, a file, a workflow, a canvas). It is stamped at most once in a few minutes, so it is \&quot;about when\&quot;, never to the second. A managed user that existed before this field was added starts at the time the field was added.  | [optional] 
**Counts** | Pointer to [**ManagedUserContentCounts**](ManagedUserContentCounts.md) |  | [optional] 

## Methods

### NewManagedUser

`func NewManagedUser(id string, managerId string, externalId string, createdAt time.Time, updatedAt time.Time, ) *ManagedUser`

NewManagedUser instantiates a new ManagedUser object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewManagedUserWithDefaults

`func NewManagedUserWithDefaults() *ManagedUser`

NewManagedUserWithDefaults instantiates a new ManagedUser object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ManagedUser) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ManagedUser) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ManagedUser) SetId(v string)`

SetId sets Id field to given value.


### GetManagerId

`func (o *ManagedUser) GetManagerId() string`

GetManagerId returns the ManagerId field if non-nil, zero value otherwise.

### GetManagerIdOk

`func (o *ManagedUser) GetManagerIdOk() (*string, bool)`

GetManagerIdOk returns a tuple with the ManagerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagerId

`func (o *ManagedUser) SetManagerId(v string)`

SetManagerId sets ManagerId field to given value.


### GetExternalId

`func (o *ManagedUser) GetExternalId() string`

GetExternalId returns the ExternalId field if non-nil, zero value otherwise.

### GetExternalIdOk

`func (o *ManagedUser) GetExternalIdOk() (*string, bool)`

GetExternalIdOk returns a tuple with the ExternalId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalId

`func (o *ManagedUser) SetExternalId(v string)`

SetExternalId sets ExternalId field to given value.


### GetMetadata

`func (o *ManagedUser) GetMetadata() map[string]interface{}`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *ManagedUser) GetMetadataOk() (*map[string]interface{}, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *ManagedUser) SetMetadata(v map[string]interface{})`

SetMetadata sets Metadata field to given value.

### HasMetadata

`func (o *ManagedUser) HasMetadata() bool`

HasMetadata returns a boolean if a field has been set.

### GetIsActive

`func (o *ManagedUser) GetIsActive() bool`

GetIsActive returns the IsActive field if non-nil, zero value otherwise.

### GetIsActiveOk

`func (o *ManagedUser) GetIsActiveOk() (*bool, bool)`

GetIsActiveOk returns a tuple with the IsActive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsActive

`func (o *ManagedUser) SetIsActive(v bool)`

SetIsActive sets IsActive field to given value.

### HasIsActive

`func (o *ManagedUser) HasIsActive() bool`

HasIsActive returns a boolean if a field has been set.

### SetIsActiveNil

`func (o *ManagedUser) SetIsActiveNil(b bool)`

 SetIsActiveNil sets the value for IsActive to be an explicit nil

### UnsetIsActive
`func (o *ManagedUser) UnsetIsActive()`

UnsetIsActive ensures that no value is present for IsActive, not even an explicit nil
### GetCreatedAt

`func (o *ManagedUser) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ManagedUser) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ManagedUser) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *ManagedUser) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ManagedUser) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ManagedUser) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetProjectId

`func (o *ManagedUser) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ManagedUser) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ManagedUser) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *ManagedUser) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### SetProjectIdNil

`func (o *ManagedUser) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *ManagedUser) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetLastActivityAt

`func (o *ManagedUser) GetLastActivityAt() time.Time`

GetLastActivityAt returns the LastActivityAt field if non-nil, zero value otherwise.

### GetLastActivityAtOk

`func (o *ManagedUser) GetLastActivityAtOk() (*time.Time, bool)`

GetLastActivityAtOk returns a tuple with the LastActivityAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastActivityAt

`func (o *ManagedUser) SetLastActivityAt(v time.Time)`

SetLastActivityAt sets LastActivityAt field to given value.

### HasLastActivityAt

`func (o *ManagedUser) HasLastActivityAt() bool`

HasLastActivityAt returns a boolean if a field has been set.

### GetCounts

`func (o *ManagedUser) GetCounts() ManagedUserContentCounts`

GetCounts returns the Counts field if non-nil, zero value otherwise.

### GetCountsOk

`func (o *ManagedUser) GetCountsOk() (*ManagedUserContentCounts, bool)`

GetCountsOk returns a tuple with the Counts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCounts

`func (o *ManagedUser) SetCounts(v ManagedUserContentCounts)`

SetCounts sets Counts field to given value.

### HasCounts

`func (o *ManagedUser) HasCounts() bool`

HasCounts returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


