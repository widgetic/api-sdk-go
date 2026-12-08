# StopWorkspaceABTestRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Revision** | Pointer to **int32** | The revision the caller last read. When it is no longer current the request is refused with 409 and &#x60;details.reason&#x60; &#x60;revision_changed&#x60;. Omit it to keep last-write-wins behaviour. | [optional] 
**WinningVariantId** | Pointer to **string** | ID of the winning variant (optional). Leave it out to stop the test with no winner. | [optional] 

## Methods

### NewStopWorkspaceABTestRequest

`func NewStopWorkspaceABTestRequest() *StopWorkspaceABTestRequest`

NewStopWorkspaceABTestRequest instantiates a new StopWorkspaceABTestRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStopWorkspaceABTestRequestWithDefaults

`func NewStopWorkspaceABTestRequestWithDefaults() *StopWorkspaceABTestRequest`

NewStopWorkspaceABTestRequestWithDefaults instantiates a new StopWorkspaceABTestRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRevision

`func (o *StopWorkspaceABTestRequest) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *StopWorkspaceABTestRequest) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *StopWorkspaceABTestRequest) SetRevision(v int32)`

SetRevision sets Revision field to given value.

### HasRevision

`func (o *StopWorkspaceABTestRequest) HasRevision() bool`

HasRevision returns a boolean if a field has been set.

### GetWinningVariantId

`func (o *StopWorkspaceABTestRequest) GetWinningVariantId() string`

GetWinningVariantId returns the WinningVariantId field if non-nil, zero value otherwise.

### GetWinningVariantIdOk

`func (o *StopWorkspaceABTestRequest) GetWinningVariantIdOk() (*string, bool)`

GetWinningVariantIdOk returns a tuple with the WinningVariantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWinningVariantId

`func (o *StopWorkspaceABTestRequest) SetWinningVariantId(v string)`

SetWinningVariantId sets WinningVariantId field to given value.

### HasWinningVariantId

`func (o *StopWorkspaceABTestRequest) HasWinningVariantId() bool`

HasWinningVariantId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


