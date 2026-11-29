# WidgetCodeChange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Path** | **string** | The path in the repository, for example &#x60;src/routes/+page.svelte&#x60;. | 
**Status** | **string** | &#x60;added&#x60; for a file that did not exist before the build, &#x60;modified&#x60; for one that did. | 
**Additions** | **int32** | Lines put in, counted over the whole file even when &#x60;patch&#x60; was cut. | 
**Deletions** | **int32** | Lines taken out, counted over the whole file even when &#x60;patch&#x60; was cut. | 
**Patch** | **string** | The change as unified hunks, with three unchanged lines of context around every change. Empty when it did not fit (then &#x60;truncated&#x60; is true). | 
**Truncated** | Pointer to **bool** | Present and true when &#x60;patch&#x60; was cut short or left out (a size bound, or a line so long it was cut). The counts stay the true ones. | [optional] 

## Methods

### NewWidgetCodeChange

`func NewWidgetCodeChange(path string, status string, additions int32, deletions int32, patch string, ) *WidgetCodeChange`

NewWidgetCodeChange instantiates a new WidgetCodeChange object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWidgetCodeChangeWithDefaults

`func NewWidgetCodeChangeWithDefaults() *WidgetCodeChange`

NewWidgetCodeChangeWithDefaults instantiates a new WidgetCodeChange object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPath

`func (o *WidgetCodeChange) GetPath() string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *WidgetCodeChange) GetPathOk() (*string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *WidgetCodeChange) SetPath(v string)`

SetPath sets Path field to given value.


### GetStatus

`func (o *WidgetCodeChange) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *WidgetCodeChange) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *WidgetCodeChange) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetAdditions

`func (o *WidgetCodeChange) GetAdditions() int32`

GetAdditions returns the Additions field if non-nil, zero value otherwise.

### GetAdditionsOk

`func (o *WidgetCodeChange) GetAdditionsOk() (*int32, bool)`

GetAdditionsOk returns a tuple with the Additions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditions

`func (o *WidgetCodeChange) SetAdditions(v int32)`

SetAdditions sets Additions field to given value.


### GetDeletions

`func (o *WidgetCodeChange) GetDeletions() int32`

GetDeletions returns the Deletions field if non-nil, zero value otherwise.

### GetDeletionsOk

`func (o *WidgetCodeChange) GetDeletionsOk() (*int32, bool)`

GetDeletionsOk returns a tuple with the Deletions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeletions

`func (o *WidgetCodeChange) SetDeletions(v int32)`

SetDeletions sets Deletions field to given value.


### GetPatch

`func (o *WidgetCodeChange) GetPatch() string`

GetPatch returns the Patch field if non-nil, zero value otherwise.

### GetPatchOk

`func (o *WidgetCodeChange) GetPatchOk() (*string, bool)`

GetPatchOk returns a tuple with the Patch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPatch

`func (o *WidgetCodeChange) SetPatch(v string)`

SetPatch sets Patch field to given value.


### GetTruncated

`func (o *WidgetCodeChange) GetTruncated() bool`

GetTruncated returns the Truncated field if non-nil, zero value otherwise.

### GetTruncatedOk

`func (o *WidgetCodeChange) GetTruncatedOk() (*bool, bool)`

GetTruncatedOk returns a tuple with the Truncated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruncated

`func (o *WidgetCodeChange) SetTruncated(v bool)`

SetTruncated sets Truncated field to given value.

### HasTruncated

`func (o *WidgetCodeChange) HasTruncated() bool`

HasTruncated returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


