# WidgetPlanDecisions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Libraries** | [**[]WidgetPlanDecisionsLibrariesInner**](WidgetPlanDecisionsLibrariesInner.md) |  | 
**Adapters** | [**[]WidgetPlanDecisionsAdaptersInner**](WidgetPlanDecisionsAdaptersInner.md) | The adapters the adapter stage attached on this turn. Empty while that stage is not applied. | 
**Look** | **string** | What the widget should look like, from what the person provided (words, pictures, a copied page, a Figma frame). May be empty. | 
**Motion** | **[]string** | The animations to apply. At most 3. | 
**Improvements** | **[]string** | Improvements that do not change what was asked. At most 3. | 
**Notes** | **[]string** | Anything else particular to this widget. At most 3. | 
**Responsive** | Pointer to [**NullableWidgetPlanDecisionsResponsive**](WidgetPlanDecisionsResponsive.md) |  | [optional] 
**Elements** | **[]string** | What a Convert-to-Widget sketch shows: one short phrase per drawn element, in layout order. Empty when the request has no sketch. At most 12. | 

## Methods

### NewWidgetPlanDecisions

`func NewWidgetPlanDecisions(libraries []WidgetPlanDecisionsLibrariesInner, adapters []WidgetPlanDecisionsAdaptersInner, look string, motion []string, improvements []string, notes []string, elements []string, ) *WidgetPlanDecisions`

NewWidgetPlanDecisions instantiates a new WidgetPlanDecisions object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWidgetPlanDecisionsWithDefaults

`func NewWidgetPlanDecisionsWithDefaults() *WidgetPlanDecisions`

NewWidgetPlanDecisionsWithDefaults instantiates a new WidgetPlanDecisions object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLibraries

`func (o *WidgetPlanDecisions) GetLibraries() []WidgetPlanDecisionsLibrariesInner`

GetLibraries returns the Libraries field if non-nil, zero value otherwise.

### GetLibrariesOk

`func (o *WidgetPlanDecisions) GetLibrariesOk() (*[]WidgetPlanDecisionsLibrariesInner, bool)`

GetLibrariesOk returns a tuple with the Libraries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLibraries

`func (o *WidgetPlanDecisions) SetLibraries(v []WidgetPlanDecisionsLibrariesInner)`

SetLibraries sets Libraries field to given value.


### GetAdapters

`func (o *WidgetPlanDecisions) GetAdapters() []WidgetPlanDecisionsAdaptersInner`

GetAdapters returns the Adapters field if non-nil, zero value otherwise.

### GetAdaptersOk

`func (o *WidgetPlanDecisions) GetAdaptersOk() (*[]WidgetPlanDecisionsAdaptersInner, bool)`

GetAdaptersOk returns a tuple with the Adapters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdapters

`func (o *WidgetPlanDecisions) SetAdapters(v []WidgetPlanDecisionsAdaptersInner)`

SetAdapters sets Adapters field to given value.


### GetLook

`func (o *WidgetPlanDecisions) GetLook() string`

GetLook returns the Look field if non-nil, zero value otherwise.

### GetLookOk

`func (o *WidgetPlanDecisions) GetLookOk() (*string, bool)`

GetLookOk returns a tuple with the Look field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLook

`func (o *WidgetPlanDecisions) SetLook(v string)`

SetLook sets Look field to given value.


### GetMotion

`func (o *WidgetPlanDecisions) GetMotion() []string`

GetMotion returns the Motion field if non-nil, zero value otherwise.

### GetMotionOk

`func (o *WidgetPlanDecisions) GetMotionOk() (*[]string, bool)`

GetMotionOk returns a tuple with the Motion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMotion

`func (o *WidgetPlanDecisions) SetMotion(v []string)`

SetMotion sets Motion field to given value.


### GetImprovements

`func (o *WidgetPlanDecisions) GetImprovements() []string`

GetImprovements returns the Improvements field if non-nil, zero value otherwise.

### GetImprovementsOk

`func (o *WidgetPlanDecisions) GetImprovementsOk() (*[]string, bool)`

GetImprovementsOk returns a tuple with the Improvements field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImprovements

`func (o *WidgetPlanDecisions) SetImprovements(v []string)`

SetImprovements sets Improvements field to given value.


### GetNotes

`func (o *WidgetPlanDecisions) GetNotes() []string`

GetNotes returns the Notes field if non-nil, zero value otherwise.

### GetNotesOk

`func (o *WidgetPlanDecisions) GetNotesOk() (*[]string, bool)`

GetNotesOk returns a tuple with the Notes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotes

`func (o *WidgetPlanDecisions) SetNotes(v []string)`

SetNotes sets Notes field to given value.


### GetResponsive

`func (o *WidgetPlanDecisions) GetResponsive() WidgetPlanDecisionsResponsive`

GetResponsive returns the Responsive field if non-nil, zero value otherwise.

### GetResponsiveOk

`func (o *WidgetPlanDecisions) GetResponsiveOk() (*WidgetPlanDecisionsResponsive, bool)`

GetResponsiveOk returns a tuple with the Responsive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponsive

`func (o *WidgetPlanDecisions) SetResponsive(v WidgetPlanDecisionsResponsive)`

SetResponsive sets Responsive field to given value.

### HasResponsive

`func (o *WidgetPlanDecisions) HasResponsive() bool`

HasResponsive returns a boolean if a field has been set.

### SetResponsiveNil

`func (o *WidgetPlanDecisions) SetResponsiveNil(b bool)`

 SetResponsiveNil sets the value for Responsive to be an explicit nil

### UnsetResponsive
`func (o *WidgetPlanDecisions) UnsetResponsive()`

UnsetResponsive ensures that no value is present for Responsive, not even an explicit nil
### GetElements

`func (o *WidgetPlanDecisions) GetElements() []string`

GetElements returns the Elements field if non-nil, zero value otherwise.

### GetElementsOk

`func (o *WidgetPlanDecisions) GetElementsOk() (*[]string, bool)`

GetElementsOk returns a tuple with the Elements field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetElements

`func (o *WidgetPlanDecisions) SetElements(v []string)`

SetElements sets Elements field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


