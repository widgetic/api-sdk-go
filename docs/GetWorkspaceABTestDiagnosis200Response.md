# GetWorkspaceABTestDiagnosis200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**ABTestDiagnosis**](ABTestDiagnosis.md) |  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewGetWorkspaceABTestDiagnosis200Response

`func NewGetWorkspaceABTestDiagnosis200Response(success bool, data ABTestDiagnosis, ) *GetWorkspaceABTestDiagnosis200Response`

NewGetWorkspaceABTestDiagnosis200Response instantiates a new GetWorkspaceABTestDiagnosis200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetWorkspaceABTestDiagnosis200ResponseWithDefaults

`func NewGetWorkspaceABTestDiagnosis200ResponseWithDefaults() *GetWorkspaceABTestDiagnosis200Response`

NewGetWorkspaceABTestDiagnosis200ResponseWithDefaults instantiates a new GetWorkspaceABTestDiagnosis200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *GetWorkspaceABTestDiagnosis200Response) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *GetWorkspaceABTestDiagnosis200Response) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *GetWorkspaceABTestDiagnosis200Response) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *GetWorkspaceABTestDiagnosis200Response) GetData() ABTestDiagnosis`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *GetWorkspaceABTestDiagnosis200Response) GetDataOk() (*ABTestDiagnosis, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *GetWorkspaceABTestDiagnosis200Response) SetData(v ABTestDiagnosis)`

SetData sets Data field to given value.


### GetMeta

`func (o *GetWorkspaceABTestDiagnosis200Response) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *GetWorkspaceABTestDiagnosis200Response) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *GetWorkspaceABTestDiagnosis200Response) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *GetWorkspaceABTestDiagnosis200Response) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


