# TranslationWithMessageResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** | Always &#x60;true&#x60; on a success. | 
**Data** | [**TranslationWithMessageResponseData**](TranslationWithMessageResponseData.md) |  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewTranslationWithMessageResponse

`func NewTranslationWithMessageResponse(success bool, data TranslationWithMessageResponseData, ) *TranslationWithMessageResponse`

NewTranslationWithMessageResponse instantiates a new TranslationWithMessageResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTranslationWithMessageResponseWithDefaults

`func NewTranslationWithMessageResponseWithDefaults() *TranslationWithMessageResponse`

NewTranslationWithMessageResponseWithDefaults instantiates a new TranslationWithMessageResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *TranslationWithMessageResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *TranslationWithMessageResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *TranslationWithMessageResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *TranslationWithMessageResponse) GetData() TranslationWithMessageResponseData`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *TranslationWithMessageResponse) GetDataOk() (*TranslationWithMessageResponseData, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *TranslationWithMessageResponse) SetData(v TranslationWithMessageResponseData)`

SetData sets Data field to given value.


### GetMeta

`func (o *TranslationWithMessageResponse) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *TranslationWithMessageResponse) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *TranslationWithMessageResponse) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *TranslationWithMessageResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


