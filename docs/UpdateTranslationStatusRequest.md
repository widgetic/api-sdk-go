# UpdateTranslationStatusRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | **string** | New status for the translation experiment | 
**Revision** | Pointer to **int32** | The revision the caller last read. When it is no longer current the request is refused with 409 and &#x60;details.reason&#x60; &#x60;revision_changed&#x60;. Omit it to keep last-write-wins behaviour. | [optional] 

## Methods

### NewUpdateTranslationStatusRequest

`func NewUpdateTranslationStatusRequest(status string, ) *UpdateTranslationStatusRequest`

NewUpdateTranslationStatusRequest instantiates a new UpdateTranslationStatusRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateTranslationStatusRequestWithDefaults

`func NewUpdateTranslationStatusRequestWithDefaults() *UpdateTranslationStatusRequest`

NewUpdateTranslationStatusRequestWithDefaults instantiates a new UpdateTranslationStatusRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *UpdateTranslationStatusRequest) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *UpdateTranslationStatusRequest) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *UpdateTranslationStatusRequest) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetRevision

`func (o *UpdateTranslationStatusRequest) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *UpdateTranslationStatusRequest) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *UpdateTranslationStatusRequest) SetRevision(v int32)`

SetRevision sets Revision field to given value.

### HasRevision

`func (o *UpdateTranslationStatusRequest) HasRevision() bool`

HasRevision returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


