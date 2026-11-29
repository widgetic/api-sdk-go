# CanvasActiveOperation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The operation to follow (&#x60;getOperation&#x60;, or the operations stream). | 
**Type** | **string** | What the operation does; &#x60;code-generate&#x60; for the build of a widget. | 
**Status** | **string** | Where the build stands. A build that has ended is never listed. | 
**Progress** | **int32** | How far the build has got, in percent. | 
**WidgetId** | **string** | The widget the build works on, the canvas&#39;s primary widget. | 

## Methods

### NewCanvasActiveOperation

`func NewCanvasActiveOperation(id string, type_ string, status string, progress int32, widgetId string, ) *CanvasActiveOperation`

NewCanvasActiveOperation instantiates a new CanvasActiveOperation object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCanvasActiveOperationWithDefaults

`func NewCanvasActiveOperationWithDefaults() *CanvasActiveOperation`

NewCanvasActiveOperationWithDefaults instantiates a new CanvasActiveOperation object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CanvasActiveOperation) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CanvasActiveOperation) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CanvasActiveOperation) SetId(v string)`

SetId sets Id field to given value.


### GetType

`func (o *CanvasActiveOperation) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CanvasActiveOperation) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CanvasActiveOperation) SetType(v string)`

SetType sets Type field to given value.


### GetStatus

`func (o *CanvasActiveOperation) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *CanvasActiveOperation) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *CanvasActiveOperation) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetProgress

`func (o *CanvasActiveOperation) GetProgress() int32`

GetProgress returns the Progress field if non-nil, zero value otherwise.

### GetProgressOk

`func (o *CanvasActiveOperation) GetProgressOk() (*int32, bool)`

GetProgressOk returns a tuple with the Progress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProgress

`func (o *CanvasActiveOperation) SetProgress(v int32)`

SetProgress sets Progress field to given value.


### GetWidgetId

`func (o *CanvasActiveOperation) GetWidgetId() string`

GetWidgetId returns the WidgetId field if non-nil, zero value otherwise.

### GetWidgetIdOk

`func (o *CanvasActiveOperation) GetWidgetIdOk() (*string, bool)`

GetWidgetIdOk returns a tuple with the WidgetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWidgetId

`func (o *CanvasActiveOperation) SetWidgetId(v string)`

SetWidgetId sets WidgetId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


