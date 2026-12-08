# GetOrganizationApiKeys200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**[]OrganizationApiKey**](OrganizationApiKey.md) |  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewGetOrganizationApiKeys200Response

`func NewGetOrganizationApiKeys200Response(success bool, data []OrganizationApiKey, ) *GetOrganizationApiKeys200Response`

NewGetOrganizationApiKeys200Response instantiates a new GetOrganizationApiKeys200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetOrganizationApiKeys200ResponseWithDefaults

`func NewGetOrganizationApiKeys200ResponseWithDefaults() *GetOrganizationApiKeys200Response`

NewGetOrganizationApiKeys200ResponseWithDefaults instantiates a new GetOrganizationApiKeys200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *GetOrganizationApiKeys200Response) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *GetOrganizationApiKeys200Response) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *GetOrganizationApiKeys200Response) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *GetOrganizationApiKeys200Response) GetData() []OrganizationApiKey`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *GetOrganizationApiKeys200Response) GetDataOk() (*[]OrganizationApiKey, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *GetOrganizationApiKeys200Response) SetData(v []OrganizationApiKey)`

SetData sets Data field to given value.


### GetMeta

`func (o *GetOrganizationApiKeys200Response) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *GetOrganizationApiKeys200Response) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *GetOrganizationApiKeys200Response) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *GetOrganizationApiKeys200Response) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


