# GetOrganizationDomains200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**[]OrganizationDomain**](OrganizationDomain.md) |  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewGetOrganizationDomains200Response

`func NewGetOrganizationDomains200Response(success bool, data []OrganizationDomain, ) *GetOrganizationDomains200Response`

NewGetOrganizationDomains200Response instantiates a new GetOrganizationDomains200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetOrganizationDomains200ResponseWithDefaults

`func NewGetOrganizationDomains200ResponseWithDefaults() *GetOrganizationDomains200Response`

NewGetOrganizationDomains200ResponseWithDefaults instantiates a new GetOrganizationDomains200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *GetOrganizationDomains200Response) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *GetOrganizationDomains200Response) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *GetOrganizationDomains200Response) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *GetOrganizationDomains200Response) GetData() []OrganizationDomain`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *GetOrganizationDomains200Response) GetDataOk() (*[]OrganizationDomain, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *GetOrganizationDomains200Response) SetData(v []OrganizationDomain)`

SetData sets Data field to given value.


### GetMeta

`func (o *GetOrganizationDomains200Response) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *GetOrganizationDomains200Response) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *GetOrganizationDomains200Response) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *GetOrganizationDomains200Response) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


