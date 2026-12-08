# GetSupportedLanguagesAnswerData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Languages** | Pointer to [**map[string]GetSupportedLanguagesAnswerDataLanguagesValue**](GetSupportedLanguagesAnswerDataLanguagesValue.md) |  | [optional] 
**Preselected** | Pointer to **[]string** |  | [optional] 

## Methods

### NewGetSupportedLanguagesAnswerData

`func NewGetSupportedLanguagesAnswerData() *GetSupportedLanguagesAnswerData`

NewGetSupportedLanguagesAnswerData instantiates a new GetSupportedLanguagesAnswerData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetSupportedLanguagesAnswerDataWithDefaults

`func NewGetSupportedLanguagesAnswerDataWithDefaults() *GetSupportedLanguagesAnswerData`

NewGetSupportedLanguagesAnswerDataWithDefaults instantiates a new GetSupportedLanguagesAnswerData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLanguages

`func (o *GetSupportedLanguagesAnswerData) GetLanguages() map[string]GetSupportedLanguagesAnswerDataLanguagesValue`

GetLanguages returns the Languages field if non-nil, zero value otherwise.

### GetLanguagesOk

`func (o *GetSupportedLanguagesAnswerData) GetLanguagesOk() (*map[string]GetSupportedLanguagesAnswerDataLanguagesValue, bool)`

GetLanguagesOk returns a tuple with the Languages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguages

`func (o *GetSupportedLanguagesAnswerData) SetLanguages(v map[string]GetSupportedLanguagesAnswerDataLanguagesValue)`

SetLanguages sets Languages field to given value.

### HasLanguages

`func (o *GetSupportedLanguagesAnswerData) HasLanguages() bool`

HasLanguages returns a boolean if a field has been set.

### GetPreselected

`func (o *GetSupportedLanguagesAnswerData) GetPreselected() []string`

GetPreselected returns the Preselected field if non-nil, zero value otherwise.

### GetPreselectedOk

`func (o *GetSupportedLanguagesAnswerData) GetPreselectedOk() (*[]string, bool)`

GetPreselectedOk returns a tuple with the Preselected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreselected

`func (o *GetSupportedLanguagesAnswerData) SetPreselected(v []string)`

SetPreselected sets Preselected field to given value.

### HasPreselected

`func (o *GetSupportedLanguagesAnswerData) HasPreselected() bool`

HasPreselected returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


