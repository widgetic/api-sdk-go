# GetOperationResponseDataMetadata

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NewCompositionId** | Pointer to **string** | The composition a finished duplication made. | [optional] 
**Warnings** | Pointer to **[]string** | The problems with the duplicate&#39;s database (for example, tables that could not be made just now), one sentence each. Absent when there is none.  | [optional] 

## Methods

### NewGetOperationResponseDataMetadata

`func NewGetOperationResponseDataMetadata() *GetOperationResponseDataMetadata`

NewGetOperationResponseDataMetadata instantiates a new GetOperationResponseDataMetadata object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetOperationResponseDataMetadataWithDefaults

`func NewGetOperationResponseDataMetadataWithDefaults() *GetOperationResponseDataMetadata`

NewGetOperationResponseDataMetadataWithDefaults instantiates a new GetOperationResponseDataMetadata object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNewCompositionId

`func (o *GetOperationResponseDataMetadata) GetNewCompositionId() string`

GetNewCompositionId returns the NewCompositionId field if non-nil, zero value otherwise.

### GetNewCompositionIdOk

`func (o *GetOperationResponseDataMetadata) GetNewCompositionIdOk() (*string, bool)`

GetNewCompositionIdOk returns a tuple with the NewCompositionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewCompositionId

`func (o *GetOperationResponseDataMetadata) SetNewCompositionId(v string)`

SetNewCompositionId sets NewCompositionId field to given value.

### HasNewCompositionId

`func (o *GetOperationResponseDataMetadata) HasNewCompositionId() bool`

HasNewCompositionId returns a boolean if a field has been set.

### GetWarnings

`func (o *GetOperationResponseDataMetadata) GetWarnings() []string`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *GetOperationResponseDataMetadata) GetWarningsOk() (*[]string, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *GetOperationResponseDataMetadata) SetWarnings(v []string)`

SetWarnings sets Warnings field to given value.

### HasWarnings

`func (o *GetOperationResponseDataMetadata) HasWarnings() bool`

HasWarnings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


