# AccountCreditTransactionListResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**[]AccountCreditTransaction**](AccountCreditTransaction.md) |  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewAccountCreditTransactionListResponse

`func NewAccountCreditTransactionListResponse(success bool, data []AccountCreditTransaction, ) *AccountCreditTransactionListResponse`

NewAccountCreditTransactionListResponse instantiates a new AccountCreditTransactionListResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAccountCreditTransactionListResponseWithDefaults

`func NewAccountCreditTransactionListResponseWithDefaults() *AccountCreditTransactionListResponse`

NewAccountCreditTransactionListResponseWithDefaults instantiates a new AccountCreditTransactionListResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *AccountCreditTransactionListResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *AccountCreditTransactionListResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *AccountCreditTransactionListResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *AccountCreditTransactionListResponse) GetData() []AccountCreditTransaction`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *AccountCreditTransactionListResponse) GetDataOk() (*[]AccountCreditTransaction, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *AccountCreditTransactionListResponse) SetData(v []AccountCreditTransaction)`

SetData sets Data field to given value.


### GetMeta

`func (o *AccountCreditTransactionListResponse) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *AccountCreditTransactionListResponse) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *AccountCreditTransactionListResponse) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *AccountCreditTransactionListResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


