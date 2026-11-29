# GetOperationResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | The operation&#39;s identifier, the &#x60;operationId&#x60; the call that started it returned | [optional] 
**Type** | Pointer to **string** | What the operation does | [optional] 
**Status** | Pointer to **string** | Where the operation stands. &#x60;completed&#x60;, &#x60;failed&#x60; and &#x60;cancelled&#x60; are final | [optional] 
**Progress** | Pointer to **int32** | How far the operation has got, in percent | [optional] 
**Metadata** | Pointer to [**GetOperationResponseDataMetadata**](GetOperationResponseDataMetadata.md) |  | [optional] 
**Error** | Pointer to **string** | Why a &#x60;failed&#x60; operation failed (absent otherwise) | [optional] 
**CreatedAt** | Pointer to **time.Time** |  | [optional] 
**UpdatedAt** | Pointer to **time.Time** |  | [optional] 

## Methods

### NewGetOperationResponseData

`func NewGetOperationResponseData() *GetOperationResponseData`

NewGetOperationResponseData instantiates a new GetOperationResponseData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetOperationResponseDataWithDefaults

`func NewGetOperationResponseDataWithDefaults() *GetOperationResponseData`

NewGetOperationResponseDataWithDefaults instantiates a new GetOperationResponseData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GetOperationResponseData) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetOperationResponseData) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetOperationResponseData) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *GetOperationResponseData) HasId() bool`

HasId returns a boolean if a field has been set.

### GetType

`func (o *GetOperationResponseData) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *GetOperationResponseData) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *GetOperationResponseData) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *GetOperationResponseData) HasType() bool`

HasType returns a boolean if a field has been set.

### GetStatus

`func (o *GetOperationResponseData) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *GetOperationResponseData) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *GetOperationResponseData) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *GetOperationResponseData) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetProgress

`func (o *GetOperationResponseData) GetProgress() int32`

GetProgress returns the Progress field if non-nil, zero value otherwise.

### GetProgressOk

`func (o *GetOperationResponseData) GetProgressOk() (*int32, bool)`

GetProgressOk returns a tuple with the Progress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProgress

`func (o *GetOperationResponseData) SetProgress(v int32)`

SetProgress sets Progress field to given value.

### HasProgress

`func (o *GetOperationResponseData) HasProgress() bool`

HasProgress returns a boolean if a field has been set.

### GetMetadata

`func (o *GetOperationResponseData) GetMetadata() GetOperationResponseDataMetadata`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *GetOperationResponseData) GetMetadataOk() (*GetOperationResponseDataMetadata, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *GetOperationResponseData) SetMetadata(v GetOperationResponseDataMetadata)`

SetMetadata sets Metadata field to given value.

### HasMetadata

`func (o *GetOperationResponseData) HasMetadata() bool`

HasMetadata returns a boolean if a field has been set.

### GetError

`func (o *GetOperationResponseData) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *GetOperationResponseData) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *GetOperationResponseData) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *GetOperationResponseData) HasError() bool`

HasError returns a boolean if a field has been set.

### GetCreatedAt

`func (o *GetOperationResponseData) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *GetOperationResponseData) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *GetOperationResponseData) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *GetOperationResponseData) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *GetOperationResponseData) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *GetOperationResponseData) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *GetOperationResponseData) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *GetOperationResponseData) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


