# AddLanguagesToTranslationRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Languages** | **[]string** |  | 
**Revision** | Pointer to **int32** | The revision the caller last read. When it is no longer current the request is refused with 409 and &#x60;details.reason&#x60; &#x60;revision_changed&#x60;. Omit it to keep last-write-wins behaviour. | [optional] 

## Methods

### NewAddLanguagesToTranslationRequest

`func NewAddLanguagesToTranslationRequest(languages []string, ) *AddLanguagesToTranslationRequest`

NewAddLanguagesToTranslationRequest instantiates a new AddLanguagesToTranslationRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAddLanguagesToTranslationRequestWithDefaults

`func NewAddLanguagesToTranslationRequestWithDefaults() *AddLanguagesToTranslationRequest`

NewAddLanguagesToTranslationRequestWithDefaults instantiates a new AddLanguagesToTranslationRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLanguages

`func (o *AddLanguagesToTranslationRequest) GetLanguages() []string`

GetLanguages returns the Languages field if non-nil, zero value otherwise.

### GetLanguagesOk

`func (o *AddLanguagesToTranslationRequest) GetLanguagesOk() (*[]string, bool)`

GetLanguagesOk returns a tuple with the Languages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguages

`func (o *AddLanguagesToTranslationRequest) SetLanguages(v []string)`

SetLanguages sets Languages field to given value.


### GetRevision

`func (o *AddLanguagesToTranslationRequest) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *AddLanguagesToTranslationRequest) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *AddLanguagesToTranslationRequest) SetRevision(v int32)`

SetRevision sets Revision field to given value.

### HasRevision

`func (o *AddLanguagesToTranslationRequest) HasRevision() bool`

HasRevision returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


