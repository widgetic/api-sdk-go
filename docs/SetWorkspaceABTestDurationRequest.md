# SetWorkspaceABTestDurationRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DurationDays** | **int32** | Duration of the test in days | 
**Revision** | Pointer to **int32** | The revision the caller last read. When it is no longer current the request is refused with 409 and &#x60;details.reason&#x60; &#x60;revision_changed&#x60;. Omit it to keep last-write-wins behaviour. | [optional] 

## Methods

### NewSetWorkspaceABTestDurationRequest

`func NewSetWorkspaceABTestDurationRequest(durationDays int32, ) *SetWorkspaceABTestDurationRequest`

NewSetWorkspaceABTestDurationRequest instantiates a new SetWorkspaceABTestDurationRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSetWorkspaceABTestDurationRequestWithDefaults

`func NewSetWorkspaceABTestDurationRequestWithDefaults() *SetWorkspaceABTestDurationRequest`

NewSetWorkspaceABTestDurationRequestWithDefaults instantiates a new SetWorkspaceABTestDurationRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDurationDays

`func (o *SetWorkspaceABTestDurationRequest) GetDurationDays() int32`

GetDurationDays returns the DurationDays field if non-nil, zero value otherwise.

### GetDurationDaysOk

`func (o *SetWorkspaceABTestDurationRequest) GetDurationDaysOk() (*int32, bool)`

GetDurationDaysOk returns a tuple with the DurationDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationDays

`func (o *SetWorkspaceABTestDurationRequest) SetDurationDays(v int32)`

SetDurationDays sets DurationDays field to given value.


### GetRevision

`func (o *SetWorkspaceABTestDurationRequest) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *SetWorkspaceABTestDurationRequest) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *SetWorkspaceABTestDurationRequest) SetRevision(v int32)`

SetRevision sets Revision field to given value.

### HasRevision

`func (o *SetWorkspaceABTestDurationRequest) HasRevision() bool`

HasRevision returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


