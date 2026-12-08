# TranslationListResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Translations** | [**[]Translation**](Translation.md) |  | 
**Count** | **int32** |  | 

## Methods

### NewTranslationListResponseData

`func NewTranslationListResponseData(translations []Translation, count int32, ) *TranslationListResponseData`

NewTranslationListResponseData instantiates a new TranslationListResponseData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTranslationListResponseDataWithDefaults

`func NewTranslationListResponseDataWithDefaults() *TranslationListResponseData`

NewTranslationListResponseDataWithDefaults instantiates a new TranslationListResponseData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTranslations

`func (o *TranslationListResponseData) GetTranslations() []Translation`

GetTranslations returns the Translations field if non-nil, zero value otherwise.

### GetTranslationsOk

`func (o *TranslationListResponseData) GetTranslationsOk() (*[]Translation, bool)`

GetTranslationsOk returns a tuple with the Translations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTranslations

`func (o *TranslationListResponseData) SetTranslations(v []Translation)`

SetTranslations sets Translations field to given value.


### GetCount

`func (o *TranslationListResponseData) GetCount() int32`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *TranslationListResponseData) GetCountOk() (*int32, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *TranslationListResponseData) SetCount(v int32)`

SetCount sets Count field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


