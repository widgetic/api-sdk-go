# WidgetNextStep

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | &#x60;n1&#x60;, &#x60;n2&#x60;, ... | 
**Label** | **string** | The request, at most 80 characters. | 
**Title** | **string** | The same request in at most five words and 40 characters, in the person&#39;s language (\&quot;Add a confetti burst\&quot;). Never empty: when the model gave none, the server cuts one from the label. | 
**Kind** | **string** |  | 
**Recommended** | **bool** | True for the first suggestion and false for the others. | 

## Methods

### NewWidgetNextStep

`func NewWidgetNextStep(id string, label string, title string, kind string, recommended bool, ) *WidgetNextStep`

NewWidgetNextStep instantiates a new WidgetNextStep object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWidgetNextStepWithDefaults

`func NewWidgetNextStepWithDefaults() *WidgetNextStep`

NewWidgetNextStepWithDefaults instantiates a new WidgetNextStep object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *WidgetNextStep) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WidgetNextStep) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WidgetNextStep) SetId(v string)`

SetId sets Id field to given value.


### GetLabel

`func (o *WidgetNextStep) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *WidgetNextStep) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *WidgetNextStep) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetTitle

`func (o *WidgetNextStep) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *WidgetNextStep) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *WidgetNextStep) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetKind

`func (o *WidgetNextStep) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *WidgetNextStep) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *WidgetNextStep) SetKind(v string)`

SetKind sets Kind field to given value.


### GetRecommended

`func (o *WidgetNextStep) GetRecommended() bool`

GetRecommended returns the Recommended field if non-nil, zero value otherwise.

### GetRecommendedOk

`func (o *WidgetNextStep) GetRecommendedOk() (*bool, bool)`

GetRecommendedOk returns a tuple with the Recommended field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecommended

`func (o *WidgetNextStep) SetRecommended(v bool)`

SetRecommended sets Recommended field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


