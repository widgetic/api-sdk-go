# Composition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier for the composition | 
**WidgetId** | **string** | ID of the widget this composition is based on | 
**Name** | **string** | Name of the composition | 
**Content** | **map[string]interface{}** | Content data for the composition | 
**ContentVersion** | Pointer to **int32** | Monotonic content version when the content_version migration is applied | [optional] 
**Status** | **string** | Current status of the composition | 
**CreatedAt** | **time.Time** | When the composition was created | 
**UpdatedAt** | **time.Time** | When the composition was last updated | 
**EmbedSettings** | Pointer to **map[string]interface{}** | Settings for embedding the composition | [optional] 
**Design** | Pointer to **map[string]interface{}** | Design settings for the composition | [optional] 
**ProjectId** | Pointer to **string** | ID of the project this composition belongs to | [optional] 
**ManagedUserId** | Pointer to **NullableString** | The managed user the composition was made for, or null when it is your own. List one managed user&#39;s compositions with the &#x60;managedUserId&#x60; or &#x60;managedUserExternalId&#x60; query parameter of &#x60;getAllCompositions&#x60;. | [optional] 
**ManagedUserExternalId** | Pointer to **NullableString** | Your own id for that managed user (the &#x60;externalId&#x60; you registered it with). Only in the contents of a project of a partner&#39;s own workspace (&#x60;getProjectContents&#x60;); null for what is the account&#39;s own. | [optional] 

## Methods

### NewComposition

`func NewComposition(id string, widgetId string, name string, content map[string]interface{}, status string, createdAt time.Time, updatedAt time.Time, ) *Composition`

NewComposition instantiates a new Composition object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCompositionWithDefaults

`func NewCompositionWithDefaults() *Composition`

NewCompositionWithDefaults instantiates a new Composition object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Composition) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Composition) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Composition) SetId(v string)`

SetId sets Id field to given value.


### GetWidgetId

`func (o *Composition) GetWidgetId() string`

GetWidgetId returns the WidgetId field if non-nil, zero value otherwise.

### GetWidgetIdOk

`func (o *Composition) GetWidgetIdOk() (*string, bool)`

GetWidgetIdOk returns a tuple with the WidgetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWidgetId

`func (o *Composition) SetWidgetId(v string)`

SetWidgetId sets WidgetId field to given value.


### GetName

`func (o *Composition) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *Composition) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *Composition) SetName(v string)`

SetName sets Name field to given value.


### GetContent

`func (o *Composition) GetContent() map[string]interface{}`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *Composition) GetContentOk() (*map[string]interface{}, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *Composition) SetContent(v map[string]interface{})`

SetContent sets Content field to given value.


### GetContentVersion

`func (o *Composition) GetContentVersion() int32`

GetContentVersion returns the ContentVersion field if non-nil, zero value otherwise.

### GetContentVersionOk

`func (o *Composition) GetContentVersionOk() (*int32, bool)`

GetContentVersionOk returns a tuple with the ContentVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentVersion

`func (o *Composition) SetContentVersion(v int32)`

SetContentVersion sets ContentVersion field to given value.

### HasContentVersion

`func (o *Composition) HasContentVersion() bool`

HasContentVersion returns a boolean if a field has been set.

### GetStatus

`func (o *Composition) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *Composition) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *Composition) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetCreatedAt

`func (o *Composition) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *Composition) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *Composition) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *Composition) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *Composition) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *Composition) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetEmbedSettings

`func (o *Composition) GetEmbedSettings() map[string]interface{}`

GetEmbedSettings returns the EmbedSettings field if non-nil, zero value otherwise.

### GetEmbedSettingsOk

`func (o *Composition) GetEmbedSettingsOk() (*map[string]interface{}, bool)`

GetEmbedSettingsOk returns a tuple with the EmbedSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmbedSettings

`func (o *Composition) SetEmbedSettings(v map[string]interface{})`

SetEmbedSettings sets EmbedSettings field to given value.

### HasEmbedSettings

`func (o *Composition) HasEmbedSettings() bool`

HasEmbedSettings returns a boolean if a field has been set.

### GetDesign

`func (o *Composition) GetDesign() map[string]interface{}`

GetDesign returns the Design field if non-nil, zero value otherwise.

### GetDesignOk

`func (o *Composition) GetDesignOk() (*map[string]interface{}, bool)`

GetDesignOk returns a tuple with the Design field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDesign

`func (o *Composition) SetDesign(v map[string]interface{})`

SetDesign sets Design field to given value.

### HasDesign

`func (o *Composition) HasDesign() bool`

HasDesign returns a boolean if a field has been set.

### GetProjectId

`func (o *Composition) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *Composition) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *Composition) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *Composition) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### GetManagedUserId

`func (o *Composition) GetManagedUserId() string`

GetManagedUserId returns the ManagedUserId field if non-nil, zero value otherwise.

### GetManagedUserIdOk

`func (o *Composition) GetManagedUserIdOk() (*string, bool)`

GetManagedUserIdOk returns a tuple with the ManagedUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagedUserId

`func (o *Composition) SetManagedUserId(v string)`

SetManagedUserId sets ManagedUserId field to given value.

### HasManagedUserId

`func (o *Composition) HasManagedUserId() bool`

HasManagedUserId returns a boolean if a field has been set.

### SetManagedUserIdNil

`func (o *Composition) SetManagedUserIdNil(b bool)`

 SetManagedUserIdNil sets the value for ManagedUserId to be an explicit nil

### UnsetManagedUserId
`func (o *Composition) UnsetManagedUserId()`

UnsetManagedUserId ensures that no value is present for ManagedUserId, not even an explicit nil
### GetManagedUserExternalId

`func (o *Composition) GetManagedUserExternalId() string`

GetManagedUserExternalId returns the ManagedUserExternalId field if non-nil, zero value otherwise.

### GetManagedUserExternalIdOk

`func (o *Composition) GetManagedUserExternalIdOk() (*string, bool)`

GetManagedUserExternalIdOk returns a tuple with the ManagedUserExternalId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagedUserExternalId

`func (o *Composition) SetManagedUserExternalId(v string)`

SetManagedUserExternalId sets ManagedUserExternalId field to given value.

### HasManagedUserExternalId

`func (o *Composition) HasManagedUserExternalId() bool`

HasManagedUserExternalId returns a boolean if a field has been set.

### SetManagedUserExternalIdNil

`func (o *Composition) SetManagedUserExternalIdNil(b bool)`

 SetManagedUserExternalIdNil sets the value for ManagedUserExternalId to be an explicit nil

### UnsetManagedUserExternalId
`func (o *Composition) UnsetManagedUserExternalId()`

UnsetManagedUserExternalId ensures that no value is present for ManagedUserExternalId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


