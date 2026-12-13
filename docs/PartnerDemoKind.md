# PartnerDemoKind

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | **string** |  | 
**Source** | **string** | &#x60;partner&#x60;: you have at least one item of this kind that is on and has a file, so widgets are given your files and Widgetic&#39;s of this kind are not offered. &#x60;widgetic&#x60;: widgets are given Widgetic&#39;s own demo content of this kind.  | 
**ActiveItems** | **int32** | Items of this kind that are on and have a file, the ones widgets are offered. | 
**TotalItems** | **int32** | Every item of this kind, the ones that are off included. This is the number &#x60;limit&#x60; holds. | 
**Limit** | **int32** | The most items of one kind you may have. | 

## Methods

### NewPartnerDemoKind

`func NewPartnerDemoKind(kind string, source string, activeItems int32, totalItems int32, limit int32, ) *PartnerDemoKind`

NewPartnerDemoKind instantiates a new PartnerDemoKind object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPartnerDemoKindWithDefaults

`func NewPartnerDemoKindWithDefaults() *PartnerDemoKind`

NewPartnerDemoKindWithDefaults instantiates a new PartnerDemoKind object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *PartnerDemoKind) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *PartnerDemoKind) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *PartnerDemoKind) SetKind(v string)`

SetKind sets Kind field to given value.


### GetSource

`func (o *PartnerDemoKind) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *PartnerDemoKind) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *PartnerDemoKind) SetSource(v string)`

SetSource sets Source field to given value.


### GetActiveItems

`func (o *PartnerDemoKind) GetActiveItems() int32`

GetActiveItems returns the ActiveItems field if non-nil, zero value otherwise.

### GetActiveItemsOk

`func (o *PartnerDemoKind) GetActiveItemsOk() (*int32, bool)`

GetActiveItemsOk returns a tuple with the ActiveItems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActiveItems

`func (o *PartnerDemoKind) SetActiveItems(v int32)`

SetActiveItems sets ActiveItems field to given value.


### GetTotalItems

`func (o *PartnerDemoKind) GetTotalItems() int32`

GetTotalItems returns the TotalItems field if non-nil, zero value otherwise.

### GetTotalItemsOk

`func (o *PartnerDemoKind) GetTotalItemsOk() (*int32, bool)`

GetTotalItemsOk returns a tuple with the TotalItems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalItems

`func (o *PartnerDemoKind) SetTotalItems(v int32)`

SetTotalItems sets TotalItems field to given value.


### GetLimit

`func (o *PartnerDemoKind) GetLimit() int32`

GetLimit returns the Limit field if non-nil, zero value otherwise.

### GetLimitOk

`func (o *PartnerDemoKind) GetLimitOk() (*int32, bool)`

GetLimitOk returns a tuple with the Limit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimit

`func (o *PartnerDemoKind) SetLimit(v int32)`

SetLimit sets Limit field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


