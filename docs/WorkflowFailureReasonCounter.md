# WorkflowFailureReasonCounter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The block (a composition) that could not be shown. | 
**Reason** | [**WorkflowFailureReason**](WorkflowFailureReason.md) |  | 
**Total** | **int32** | How many tries failed for this reason. | 

## Methods

### NewWorkflowFailureReasonCounter

`func NewWorkflowFailureReasonCounter(id string, reason WorkflowFailureReason, total int32, ) *WorkflowFailureReasonCounter`

NewWorkflowFailureReasonCounter instantiates a new WorkflowFailureReasonCounter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWorkflowFailureReasonCounterWithDefaults

`func NewWorkflowFailureReasonCounterWithDefaults() *WorkflowFailureReasonCounter`

NewWorkflowFailureReasonCounterWithDefaults instantiates a new WorkflowFailureReasonCounter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *WorkflowFailureReasonCounter) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WorkflowFailureReasonCounter) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WorkflowFailureReasonCounter) SetId(v string)`

SetId sets Id field to given value.


### GetReason

`func (o *WorkflowFailureReasonCounter) GetReason() WorkflowFailureReason`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *WorkflowFailureReasonCounter) GetReasonOk() (*WorkflowFailureReason, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *WorkflowFailureReasonCounter) SetReason(v WorkflowFailureReason)`

SetReason sets Reason field to given value.


### GetTotal

`func (o *WorkflowFailureReasonCounter) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *WorkflowFailureReasonCounter) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *WorkflowFailureReasonCounter) SetTotal(v int32)`

SetTotal sets Total field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


