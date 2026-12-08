# CreateCompositionFromWidgetRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Content** | Pointer to **map[string]interface{}** |  | [optional] 
**Design** | Pointer to **map[string]interface{}** |  | [optional] 
**EmbedSettings** | Pointer to **map[string]interface{}** |  | [optional] 
**Locale** | Pointer to **string** |  | [optional] 
**ManagedUserId** | Pointer to **string** | The managed user the composition is made for (Widgetic&#39;s id for the user). Partners only, with an active partner API key. Leave it out when the widget is already tagged with a managed user; when you send it, it must match that tag. | [optional] 

## Methods

### NewCreateCompositionFromWidgetRequest

`func NewCreateCompositionFromWidgetRequest(name string, ) *CreateCompositionFromWidgetRequest`

NewCreateCompositionFromWidgetRequest instantiates a new CreateCompositionFromWidgetRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateCompositionFromWidgetRequestWithDefaults

`func NewCreateCompositionFromWidgetRequestWithDefaults() *CreateCompositionFromWidgetRequest`

NewCreateCompositionFromWidgetRequestWithDefaults instantiates a new CreateCompositionFromWidgetRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateCompositionFromWidgetRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateCompositionFromWidgetRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateCompositionFromWidgetRequest) SetName(v string)`

SetName sets Name field to given value.


### GetContent

`func (o *CreateCompositionFromWidgetRequest) GetContent() map[string]interface{}`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *CreateCompositionFromWidgetRequest) GetContentOk() (*map[string]interface{}, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *CreateCompositionFromWidgetRequest) SetContent(v map[string]interface{})`

SetContent sets Content field to given value.

### HasContent

`func (o *CreateCompositionFromWidgetRequest) HasContent() bool`

HasContent returns a boolean if a field has been set.

### GetDesign

`func (o *CreateCompositionFromWidgetRequest) GetDesign() map[string]interface{}`

GetDesign returns the Design field if non-nil, zero value otherwise.

### GetDesignOk

`func (o *CreateCompositionFromWidgetRequest) GetDesignOk() (*map[string]interface{}, bool)`

GetDesignOk returns a tuple with the Design field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDesign

`func (o *CreateCompositionFromWidgetRequest) SetDesign(v map[string]interface{})`

SetDesign sets Design field to given value.

### HasDesign

`func (o *CreateCompositionFromWidgetRequest) HasDesign() bool`

HasDesign returns a boolean if a field has been set.

### SetDesignNil

`func (o *CreateCompositionFromWidgetRequest) SetDesignNil(b bool)`

 SetDesignNil sets the value for Design to be an explicit nil

### UnsetDesign
`func (o *CreateCompositionFromWidgetRequest) UnsetDesign()`

UnsetDesign ensures that no value is present for Design, not even an explicit nil
### GetEmbedSettings

`func (o *CreateCompositionFromWidgetRequest) GetEmbedSettings() map[string]interface{}`

GetEmbedSettings returns the EmbedSettings field if non-nil, zero value otherwise.

### GetEmbedSettingsOk

`func (o *CreateCompositionFromWidgetRequest) GetEmbedSettingsOk() (*map[string]interface{}, bool)`

GetEmbedSettingsOk returns a tuple with the EmbedSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmbedSettings

`func (o *CreateCompositionFromWidgetRequest) SetEmbedSettings(v map[string]interface{})`

SetEmbedSettings sets EmbedSettings field to given value.

### HasEmbedSettings

`func (o *CreateCompositionFromWidgetRequest) HasEmbedSettings() bool`

HasEmbedSettings returns a boolean if a field has been set.

### GetLocale

`func (o *CreateCompositionFromWidgetRequest) GetLocale() string`

GetLocale returns the Locale field if non-nil, zero value otherwise.

### GetLocaleOk

`func (o *CreateCompositionFromWidgetRequest) GetLocaleOk() (*string, bool)`

GetLocaleOk returns a tuple with the Locale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocale

`func (o *CreateCompositionFromWidgetRequest) SetLocale(v string)`

SetLocale sets Locale field to given value.

### HasLocale

`func (o *CreateCompositionFromWidgetRequest) HasLocale() bool`

HasLocale returns a boolean if a field has been set.

### GetManagedUserId

`func (o *CreateCompositionFromWidgetRequest) GetManagedUserId() string`

GetManagedUserId returns the ManagedUserId field if non-nil, zero value otherwise.

### GetManagedUserIdOk

`func (o *CreateCompositionFromWidgetRequest) GetManagedUserIdOk() (*string, bool)`

GetManagedUserIdOk returns a tuple with the ManagedUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagedUserId

`func (o *CreateCompositionFromWidgetRequest) SetManagedUserId(v string)`

SetManagedUserId sets ManagedUserId field to given value.

### HasManagedUserId

`func (o *CreateCompositionFromWidgetRequest) HasManagedUserId() bool`

HasManagedUserId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


