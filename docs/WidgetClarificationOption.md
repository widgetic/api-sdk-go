# WidgetClarificationOption

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | &#x60;q1o1&#x60;, &#x60;q1o2&#x60;, ... Stable within the card. | 
**Label** | **string** | The option text, at most 60 characters, including the parenthesised recommendation word on the recommended option (for example &#x60;Three plans (Recommended)&#x60;). | 
**Recommended** | **bool** | True for the one option the assistant recommends. It is always the first option when set. The server composes the recommendation word into &#x60;label&#x60;; clients may still draw a badge. | 

## Methods

### NewWidgetClarificationOption

`func NewWidgetClarificationOption(id string, label string, recommended bool, ) *WidgetClarificationOption`

NewWidgetClarificationOption instantiates a new WidgetClarificationOption object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWidgetClarificationOptionWithDefaults

`func NewWidgetClarificationOptionWithDefaults() *WidgetClarificationOption`

NewWidgetClarificationOptionWithDefaults instantiates a new WidgetClarificationOption object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *WidgetClarificationOption) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WidgetClarificationOption) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WidgetClarificationOption) SetId(v string)`

SetId sets Id field to given value.


### GetLabel

`func (o *WidgetClarificationOption) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *WidgetClarificationOption) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *WidgetClarificationOption) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetRecommended

`func (o *WidgetClarificationOption) GetRecommended() bool`

GetRecommended returns the Recommended field if non-nil, zero value otherwise.

### GetRecommendedOk

`func (o *WidgetClarificationOption) GetRecommendedOk() (*bool, bool)`

GetRecommendedOk returns a tuple with the Recommended field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecommended

`func (o *WidgetClarificationOption) SetRecommended(v bool)`

SetRecommended sets Recommended field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


