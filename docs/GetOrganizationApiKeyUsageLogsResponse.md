# GetOrganizationApiKeyUsageLogsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** | Always &#x60;true&#x60; on a success. | 
**Data** | [**GetOrganizationApiKeyUsageLogsResponseData**](GetOrganizationApiKeyUsageLogsResponseData.md) |  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewGetOrganizationApiKeyUsageLogsResponse

`func NewGetOrganizationApiKeyUsageLogsResponse(success bool, data GetOrganizationApiKeyUsageLogsResponseData, ) *GetOrganizationApiKeyUsageLogsResponse`

NewGetOrganizationApiKeyUsageLogsResponse instantiates a new GetOrganizationApiKeyUsageLogsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetOrganizationApiKeyUsageLogsResponseWithDefaults

`func NewGetOrganizationApiKeyUsageLogsResponseWithDefaults() *GetOrganizationApiKeyUsageLogsResponse`

NewGetOrganizationApiKeyUsageLogsResponseWithDefaults instantiates a new GetOrganizationApiKeyUsageLogsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *GetOrganizationApiKeyUsageLogsResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *GetOrganizationApiKeyUsageLogsResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *GetOrganizationApiKeyUsageLogsResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *GetOrganizationApiKeyUsageLogsResponse) GetData() GetOrganizationApiKeyUsageLogsResponseData`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *GetOrganizationApiKeyUsageLogsResponse) GetDataOk() (*GetOrganizationApiKeyUsageLogsResponseData, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *GetOrganizationApiKeyUsageLogsResponse) SetData(v GetOrganizationApiKeyUsageLogsResponseData)`

SetData sets Data field to given value.


### GetMeta

`func (o *GetOrganizationApiKeyUsageLogsResponse) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *GetOrganizationApiKeyUsageLogsResponse) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *GetOrganizationApiKeyUsageLogsResponse) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *GetOrganizationApiKeyUsageLogsResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


