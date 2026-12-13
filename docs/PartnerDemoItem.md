# PartnerDemoItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Kind** | **string** | What the file is. Read from the file and never changed. | 
**Name** | **string** | The name widgets are given for the item (&#x60;w_&#x60; and 16 letters and digits). Made when the item is added and never changed. | 
**Label** | **NullableString** | A name for you to recognise the item by. Widgets never show it. | 
**Position** | **int32** | Where it stands in the series of its kind. Smallest first; the same position is ordered by the day it was added. | 
**Active** | **bool** | Whether widgets are offered it. An item that is off stays in the library and its address keeps working. | 
**Status** | **string** | &#x60;ready&#x60;: widgets can be given the file. &#x60;file_removed&#x60;: the upload it held was deleted. &#x60;file_unavailable&#x60;: the file exists and must not be shown (it was quarantined or found infected). An item that is not &#x60;ready&#x60; is offered to no widget until it is given a file.  | 
**File** | [**NullablePartnerDemoFile**](PartnerDemoFile.md) | Null unless &#x60;status&#x60; is &#x60;ready&#x60;. | 
**Poster** | [**NullablePartnerDemoPoster**](PartnerDemoPoster.md) | A video&#39;s poster image. Null for any other kind and for a video without one. | 
**Address** | **NullableString** | The address widgets are given for the file (&#x60;&lt;api&gt;/demo-media/&lt;name&gt;.&lt;extension&gt;&#x60;). Null while the item has no file to show. | 
**PosterAddress** | **NullableString** | The address widgets are given for the poster. Null without one. | 
**CreatedAt** | **time.Time** |  | 
**UpdatedAt** | **time.Time** |  | 

## Methods

### NewPartnerDemoItem

`func NewPartnerDemoItem(id string, kind string, name string, label NullableString, position int32, active bool, status string, file NullablePartnerDemoFile, poster NullablePartnerDemoPoster, address NullableString, posterAddress NullableString, createdAt time.Time, updatedAt time.Time, ) *PartnerDemoItem`

NewPartnerDemoItem instantiates a new PartnerDemoItem object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPartnerDemoItemWithDefaults

`func NewPartnerDemoItemWithDefaults() *PartnerDemoItem`

NewPartnerDemoItemWithDefaults instantiates a new PartnerDemoItem object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *PartnerDemoItem) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PartnerDemoItem) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PartnerDemoItem) SetId(v string)`

SetId sets Id field to given value.


### GetKind

`func (o *PartnerDemoItem) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *PartnerDemoItem) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *PartnerDemoItem) SetKind(v string)`

SetKind sets Kind field to given value.


### GetName

`func (o *PartnerDemoItem) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PartnerDemoItem) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PartnerDemoItem) SetName(v string)`

SetName sets Name field to given value.


### GetLabel

`func (o *PartnerDemoItem) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *PartnerDemoItem) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *PartnerDemoItem) SetLabel(v string)`

SetLabel sets Label field to given value.


### SetLabelNil

`func (o *PartnerDemoItem) SetLabelNil(b bool)`

 SetLabelNil sets the value for Label to be an explicit nil

### UnsetLabel
`func (o *PartnerDemoItem) UnsetLabel()`

UnsetLabel ensures that no value is present for Label, not even an explicit nil
### GetPosition

`func (o *PartnerDemoItem) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *PartnerDemoItem) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *PartnerDemoItem) SetPosition(v int32)`

SetPosition sets Position field to given value.


### GetActive

`func (o *PartnerDemoItem) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *PartnerDemoItem) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *PartnerDemoItem) SetActive(v bool)`

SetActive sets Active field to given value.


### GetStatus

`func (o *PartnerDemoItem) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PartnerDemoItem) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PartnerDemoItem) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetFile

`func (o *PartnerDemoItem) GetFile() PartnerDemoFile`

GetFile returns the File field if non-nil, zero value otherwise.

### GetFileOk

`func (o *PartnerDemoItem) GetFileOk() (*PartnerDemoFile, bool)`

GetFileOk returns a tuple with the File field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFile

`func (o *PartnerDemoItem) SetFile(v PartnerDemoFile)`

SetFile sets File field to given value.


### SetFileNil

`func (o *PartnerDemoItem) SetFileNil(b bool)`

 SetFileNil sets the value for File to be an explicit nil

### UnsetFile
`func (o *PartnerDemoItem) UnsetFile()`

UnsetFile ensures that no value is present for File, not even an explicit nil
### GetPoster

`func (o *PartnerDemoItem) GetPoster() PartnerDemoPoster`

GetPoster returns the Poster field if non-nil, zero value otherwise.

### GetPosterOk

`func (o *PartnerDemoItem) GetPosterOk() (*PartnerDemoPoster, bool)`

GetPosterOk returns a tuple with the Poster field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPoster

`func (o *PartnerDemoItem) SetPoster(v PartnerDemoPoster)`

SetPoster sets Poster field to given value.


### SetPosterNil

`func (o *PartnerDemoItem) SetPosterNil(b bool)`

 SetPosterNil sets the value for Poster to be an explicit nil

### UnsetPoster
`func (o *PartnerDemoItem) UnsetPoster()`

UnsetPoster ensures that no value is present for Poster, not even an explicit nil
### GetAddress

`func (o *PartnerDemoItem) GetAddress() string`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *PartnerDemoItem) GetAddressOk() (*string, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *PartnerDemoItem) SetAddress(v string)`

SetAddress sets Address field to given value.


### SetAddressNil

`func (o *PartnerDemoItem) SetAddressNil(b bool)`

 SetAddressNil sets the value for Address to be an explicit nil

### UnsetAddress
`func (o *PartnerDemoItem) UnsetAddress()`

UnsetAddress ensures that no value is present for Address, not even an explicit nil
### GetPosterAddress

`func (o *PartnerDemoItem) GetPosterAddress() string`

GetPosterAddress returns the PosterAddress field if non-nil, zero value otherwise.

### GetPosterAddressOk

`func (o *PartnerDemoItem) GetPosterAddressOk() (*string, bool)`

GetPosterAddressOk returns a tuple with the PosterAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosterAddress

`func (o *PartnerDemoItem) SetPosterAddress(v string)`

SetPosterAddress sets PosterAddress field to given value.


### SetPosterAddressNil

`func (o *PartnerDemoItem) SetPosterAddressNil(b bool)`

 SetPosterAddressNil sets the value for PosterAddress to be an explicit nil

### UnsetPosterAddress
`func (o *PartnerDemoItem) UnsetPosterAddress()`

UnsetPosterAddress ensures that no value is present for PosterAddress, not even an explicit nil
### GetCreatedAt

`func (o *PartnerDemoItem) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *PartnerDemoItem) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *PartnerDemoItem) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *PartnerDemoItem) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *PartnerDemoItem) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *PartnerDemoItem) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


