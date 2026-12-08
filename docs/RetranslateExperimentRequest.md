# RetranslateExperimentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Languages** | Pointer to **[]string** | Specific languages to retranslate (optional) | [optional] 
**Revision** | Pointer to **int32** | The revision the caller last read. When it is no longer current the request is refused with 409 and &#x60;details.reason&#x60; &#x60;revision_changed&#x60;. Omit it to keep last-write-wins behaviour. | [optional] 

## Methods

### NewRetranslateExperimentRequest

`func NewRetranslateExperimentRequest() *RetranslateExperimentRequest`

NewRetranslateExperimentRequest instantiates a new RetranslateExperimentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRetranslateExperimentRequestWithDefaults

`func NewRetranslateExperimentRequestWithDefaults() *RetranslateExperimentRequest`

NewRetranslateExperimentRequestWithDefaults instantiates a new RetranslateExperimentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLanguages

`func (o *RetranslateExperimentRequest) GetLanguages() []string`

GetLanguages returns the Languages field if non-nil, zero value otherwise.

### GetLanguagesOk

`func (o *RetranslateExperimentRequest) GetLanguagesOk() (*[]string, bool)`

GetLanguagesOk returns a tuple with the Languages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguages

`func (o *RetranslateExperimentRequest) SetLanguages(v []string)`

SetLanguages sets Languages field to given value.

### HasLanguages

`func (o *RetranslateExperimentRequest) HasLanguages() bool`

HasLanguages returns a boolean if a field has been set.

### GetRevision

`func (o *RetranslateExperimentRequest) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *RetranslateExperimentRequest) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *RetranslateExperimentRequest) SetRevision(v int32)`

SetRevision sets Revision field to given value.

### HasRevision

`func (o *RetranslateExperimentRequest) HasRevision() bool`

HasRevision returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


