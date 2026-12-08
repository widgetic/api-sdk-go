# TranslationVariant

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Unique identifier for the translation variant | [optional] 
**TranslationId** | Pointer to **string** | ID of the parent translation experiment | [optional] 
**CompositionId** | Pointer to **string** | ID of the translated composition | [optional] 
**LanguageCode** | Pointer to **string** | Language code for this variant | [optional] 
**LanguageName** | Pointer to **string** | Human-readable language name | [optional] 
**IsRoot** | Pointer to **bool** | Whether this is the original/root language variant | [optional] 
**EmbedCode** | Pointer to **string** | Generated embed code for this language variant | [optional] 
**TotalViews** | Pointer to **int32** | Total number of views for this language variant | [optional] 
**Status** | Pointer to **string** | Current status of this translation variant | [optional] 
**TranslationProgress** | Pointer to **float32** | Translation completion progress percentage | [optional] 
**CreatedAt** | Pointer to **time.Time** | When the variant was created | [optional] 
**UpdatedAt** | Pointer to **time.Time** | When the variant was last updated | [optional] 

## Methods

### NewTranslationVariant

`func NewTranslationVariant() *TranslationVariant`

NewTranslationVariant instantiates a new TranslationVariant object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTranslationVariantWithDefaults

`func NewTranslationVariantWithDefaults() *TranslationVariant`

NewTranslationVariantWithDefaults instantiates a new TranslationVariant object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *TranslationVariant) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *TranslationVariant) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *TranslationVariant) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *TranslationVariant) HasId() bool`

HasId returns a boolean if a field has been set.

### GetTranslationId

`func (o *TranslationVariant) GetTranslationId() string`

GetTranslationId returns the TranslationId field if non-nil, zero value otherwise.

### GetTranslationIdOk

`func (o *TranslationVariant) GetTranslationIdOk() (*string, bool)`

GetTranslationIdOk returns a tuple with the TranslationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTranslationId

`func (o *TranslationVariant) SetTranslationId(v string)`

SetTranslationId sets TranslationId field to given value.

### HasTranslationId

`func (o *TranslationVariant) HasTranslationId() bool`

HasTranslationId returns a boolean if a field has been set.

### GetCompositionId

`func (o *TranslationVariant) GetCompositionId() string`

GetCompositionId returns the CompositionId field if non-nil, zero value otherwise.

### GetCompositionIdOk

`func (o *TranslationVariant) GetCompositionIdOk() (*string, bool)`

GetCompositionIdOk returns a tuple with the CompositionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompositionId

`func (o *TranslationVariant) SetCompositionId(v string)`

SetCompositionId sets CompositionId field to given value.

### HasCompositionId

`func (o *TranslationVariant) HasCompositionId() bool`

HasCompositionId returns a boolean if a field has been set.

### GetLanguageCode

`func (o *TranslationVariant) GetLanguageCode() string`

GetLanguageCode returns the LanguageCode field if non-nil, zero value otherwise.

### GetLanguageCodeOk

`func (o *TranslationVariant) GetLanguageCodeOk() (*string, bool)`

GetLanguageCodeOk returns a tuple with the LanguageCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguageCode

`func (o *TranslationVariant) SetLanguageCode(v string)`

SetLanguageCode sets LanguageCode field to given value.

### HasLanguageCode

`func (o *TranslationVariant) HasLanguageCode() bool`

HasLanguageCode returns a boolean if a field has been set.

### GetLanguageName

`func (o *TranslationVariant) GetLanguageName() string`

GetLanguageName returns the LanguageName field if non-nil, zero value otherwise.

### GetLanguageNameOk

`func (o *TranslationVariant) GetLanguageNameOk() (*string, bool)`

GetLanguageNameOk returns a tuple with the LanguageName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguageName

`func (o *TranslationVariant) SetLanguageName(v string)`

SetLanguageName sets LanguageName field to given value.

### HasLanguageName

`func (o *TranslationVariant) HasLanguageName() bool`

HasLanguageName returns a boolean if a field has been set.

### GetIsRoot

`func (o *TranslationVariant) GetIsRoot() bool`

GetIsRoot returns the IsRoot field if non-nil, zero value otherwise.

### GetIsRootOk

`func (o *TranslationVariant) GetIsRootOk() (*bool, bool)`

GetIsRootOk returns a tuple with the IsRoot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsRoot

`func (o *TranslationVariant) SetIsRoot(v bool)`

SetIsRoot sets IsRoot field to given value.

### HasIsRoot

`func (o *TranslationVariant) HasIsRoot() bool`

HasIsRoot returns a boolean if a field has been set.

### GetEmbedCode

`func (o *TranslationVariant) GetEmbedCode() string`

GetEmbedCode returns the EmbedCode field if non-nil, zero value otherwise.

### GetEmbedCodeOk

`func (o *TranslationVariant) GetEmbedCodeOk() (*string, bool)`

GetEmbedCodeOk returns a tuple with the EmbedCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmbedCode

`func (o *TranslationVariant) SetEmbedCode(v string)`

SetEmbedCode sets EmbedCode field to given value.

### HasEmbedCode

`func (o *TranslationVariant) HasEmbedCode() bool`

HasEmbedCode returns a boolean if a field has been set.

### GetTotalViews

`func (o *TranslationVariant) GetTotalViews() int32`

GetTotalViews returns the TotalViews field if non-nil, zero value otherwise.

### GetTotalViewsOk

`func (o *TranslationVariant) GetTotalViewsOk() (*int32, bool)`

GetTotalViewsOk returns a tuple with the TotalViews field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalViews

`func (o *TranslationVariant) SetTotalViews(v int32)`

SetTotalViews sets TotalViews field to given value.

### HasTotalViews

`func (o *TranslationVariant) HasTotalViews() bool`

HasTotalViews returns a boolean if a field has been set.

### GetStatus

`func (o *TranslationVariant) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *TranslationVariant) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *TranslationVariant) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *TranslationVariant) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetTranslationProgress

`func (o *TranslationVariant) GetTranslationProgress() float32`

GetTranslationProgress returns the TranslationProgress field if non-nil, zero value otherwise.

### GetTranslationProgressOk

`func (o *TranslationVariant) GetTranslationProgressOk() (*float32, bool)`

GetTranslationProgressOk returns a tuple with the TranslationProgress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTranslationProgress

`func (o *TranslationVariant) SetTranslationProgress(v float32)`

SetTranslationProgress sets TranslationProgress field to given value.

### HasTranslationProgress

`func (o *TranslationVariant) HasTranslationProgress() bool`

HasTranslationProgress returns a boolean if a field has been set.

### GetCreatedAt

`func (o *TranslationVariant) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *TranslationVariant) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *TranslationVariant) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *TranslationVariant) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *TranslationVariant) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *TranslationVariant) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *TranslationVariant) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *TranslationVariant) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


