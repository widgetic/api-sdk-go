# WidgetPlanTask

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | &#x60;t1&#x60;, &#x60;t2&#x60;, ... Stable for the life of the plan. | 
**Label** | **string** | The step, in the language the person wrote in. At most 90 characters. | 
**Kind** | **string** | What the step is about, so a client can pick an icon. | 
**Status** | **string** | Where the step stands. At most one step is &#x60;in_progress&#x60;. | 

## Methods

### NewWidgetPlanTask

`func NewWidgetPlanTask(id string, label string, kind string, status string, ) *WidgetPlanTask`

NewWidgetPlanTask instantiates a new WidgetPlanTask object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWidgetPlanTaskWithDefaults

`func NewWidgetPlanTaskWithDefaults() *WidgetPlanTask`

NewWidgetPlanTaskWithDefaults instantiates a new WidgetPlanTask object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *WidgetPlanTask) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WidgetPlanTask) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WidgetPlanTask) SetId(v string)`

SetId sets Id field to given value.


### GetLabel

`func (o *WidgetPlanTask) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *WidgetPlanTask) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *WidgetPlanTask) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetKind

`func (o *WidgetPlanTask) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *WidgetPlanTask) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *WidgetPlanTask) SetKind(v string)`

SetKind sets Kind field to given value.


### GetStatus

`func (o *WidgetPlanTask) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *WidgetPlanTask) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *WidgetPlanTask) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


