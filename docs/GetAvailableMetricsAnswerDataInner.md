# GetAvailableMetricsAnswerDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Metric identifier | [optional] 
**Name** | Pointer to **string** | Human-readable metric name | [optional] 
**Description** | Pointer to **string** | What counts as one conversion of this goal | [optional] 
**Tracking** | Pointer to **string** | automatic: recognised by the embed SDK from what visitors do. widget-event: counted only when the widget reports it. | [optional] 
**SupportsElementTarget** | Pointer to **bool** | Whether a version can name the element of its widget that counts (goal_target) | [optional] 
**Available** | Pointer to **bool** | Whether a test can be created with this goal | [optional] 
**UnavailableReason** | Pointer to **string** | Why the goal cannot be chosen; present when available is false | [optional] 

## Methods

### NewGetAvailableMetricsAnswerDataInner

`func NewGetAvailableMetricsAnswerDataInner() *GetAvailableMetricsAnswerDataInner`

NewGetAvailableMetricsAnswerDataInner instantiates a new GetAvailableMetricsAnswerDataInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetAvailableMetricsAnswerDataInnerWithDefaults

`func NewGetAvailableMetricsAnswerDataInnerWithDefaults() *GetAvailableMetricsAnswerDataInner`

NewGetAvailableMetricsAnswerDataInnerWithDefaults instantiates a new GetAvailableMetricsAnswerDataInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GetAvailableMetricsAnswerDataInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetAvailableMetricsAnswerDataInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetAvailableMetricsAnswerDataInner) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *GetAvailableMetricsAnswerDataInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *GetAvailableMetricsAnswerDataInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetAvailableMetricsAnswerDataInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetAvailableMetricsAnswerDataInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *GetAvailableMetricsAnswerDataInner) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *GetAvailableMetricsAnswerDataInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *GetAvailableMetricsAnswerDataInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *GetAvailableMetricsAnswerDataInner) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *GetAvailableMetricsAnswerDataInner) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetTracking

`func (o *GetAvailableMetricsAnswerDataInner) GetTracking() string`

GetTracking returns the Tracking field if non-nil, zero value otherwise.

### GetTrackingOk

`func (o *GetAvailableMetricsAnswerDataInner) GetTrackingOk() (*string, bool)`

GetTrackingOk returns a tuple with the Tracking field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTracking

`func (o *GetAvailableMetricsAnswerDataInner) SetTracking(v string)`

SetTracking sets Tracking field to given value.

### HasTracking

`func (o *GetAvailableMetricsAnswerDataInner) HasTracking() bool`

HasTracking returns a boolean if a field has been set.

### GetSupportsElementTarget

`func (o *GetAvailableMetricsAnswerDataInner) GetSupportsElementTarget() bool`

GetSupportsElementTarget returns the SupportsElementTarget field if non-nil, zero value otherwise.

### GetSupportsElementTargetOk

`func (o *GetAvailableMetricsAnswerDataInner) GetSupportsElementTargetOk() (*bool, bool)`

GetSupportsElementTargetOk returns a tuple with the SupportsElementTarget field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupportsElementTarget

`func (o *GetAvailableMetricsAnswerDataInner) SetSupportsElementTarget(v bool)`

SetSupportsElementTarget sets SupportsElementTarget field to given value.

### HasSupportsElementTarget

`func (o *GetAvailableMetricsAnswerDataInner) HasSupportsElementTarget() bool`

HasSupportsElementTarget returns a boolean if a field has been set.

### GetAvailable

`func (o *GetAvailableMetricsAnswerDataInner) GetAvailable() bool`

GetAvailable returns the Available field if non-nil, zero value otherwise.

### GetAvailableOk

`func (o *GetAvailableMetricsAnswerDataInner) GetAvailableOk() (*bool, bool)`

GetAvailableOk returns a tuple with the Available field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailable

`func (o *GetAvailableMetricsAnswerDataInner) SetAvailable(v bool)`

SetAvailable sets Available field to given value.

### HasAvailable

`func (o *GetAvailableMetricsAnswerDataInner) HasAvailable() bool`

HasAvailable returns a boolean if a field has been set.

### GetUnavailableReason

`func (o *GetAvailableMetricsAnswerDataInner) GetUnavailableReason() string`

GetUnavailableReason returns the UnavailableReason field if non-nil, zero value otherwise.

### GetUnavailableReasonOk

`func (o *GetAvailableMetricsAnswerDataInner) GetUnavailableReasonOk() (*string, bool)`

GetUnavailableReasonOk returns a tuple with the UnavailableReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnavailableReason

`func (o *GetAvailableMetricsAnswerDataInner) SetUnavailableReason(v string)`

SetUnavailableReason sets UnavailableReason field to given value.

### HasUnavailableReason

`func (o *GetAvailableMetricsAnswerDataInner) HasUnavailableReason() bool`

HasUnavailableReason returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


