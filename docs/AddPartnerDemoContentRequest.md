# AddPartnerDemoContentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**UploadId** | **string** | A file you uploaded with your own key (&#x60;uploadFile&#x60;), without naming a customer: an image, a video, a sound or a PDF document. Its kind is the kind of the file.  | 
**PosterUploadId** | Pointer to **NullableString** | An image you uploaded, shown before the video plays. For a video only. | [optional] 
**Label** | Pointer to **NullableString** | A name for you to recognise the item by. | [optional] 
**Position** | Pointer to **int32** | Where it stands in the series of its kind. Left out, it goes after the last item of its kind. | [optional] 
**Active** | Pointer to **bool** | Whether widgets are offered it. | [optional] [default to true]

## Methods

### NewAddPartnerDemoContentRequest

`func NewAddPartnerDemoContentRequest(uploadId string, ) *AddPartnerDemoContentRequest`

NewAddPartnerDemoContentRequest instantiates a new AddPartnerDemoContentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAddPartnerDemoContentRequestWithDefaults

`func NewAddPartnerDemoContentRequestWithDefaults() *AddPartnerDemoContentRequest`

NewAddPartnerDemoContentRequestWithDefaults instantiates a new AddPartnerDemoContentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUploadId

`func (o *AddPartnerDemoContentRequest) GetUploadId() string`

GetUploadId returns the UploadId field if non-nil, zero value otherwise.

### GetUploadIdOk

`func (o *AddPartnerDemoContentRequest) GetUploadIdOk() (*string, bool)`

GetUploadIdOk returns a tuple with the UploadId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUploadId

`func (o *AddPartnerDemoContentRequest) SetUploadId(v string)`

SetUploadId sets UploadId field to given value.


### GetPosterUploadId

`func (o *AddPartnerDemoContentRequest) GetPosterUploadId() string`

GetPosterUploadId returns the PosterUploadId field if non-nil, zero value otherwise.

### GetPosterUploadIdOk

`func (o *AddPartnerDemoContentRequest) GetPosterUploadIdOk() (*string, bool)`

GetPosterUploadIdOk returns a tuple with the PosterUploadId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosterUploadId

`func (o *AddPartnerDemoContentRequest) SetPosterUploadId(v string)`

SetPosterUploadId sets PosterUploadId field to given value.

### HasPosterUploadId

`func (o *AddPartnerDemoContentRequest) HasPosterUploadId() bool`

HasPosterUploadId returns a boolean if a field has been set.

### SetPosterUploadIdNil

`func (o *AddPartnerDemoContentRequest) SetPosterUploadIdNil(b bool)`

 SetPosterUploadIdNil sets the value for PosterUploadId to be an explicit nil

### UnsetPosterUploadId
`func (o *AddPartnerDemoContentRequest) UnsetPosterUploadId()`

UnsetPosterUploadId ensures that no value is present for PosterUploadId, not even an explicit nil
### GetLabel

`func (o *AddPartnerDemoContentRequest) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *AddPartnerDemoContentRequest) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *AddPartnerDemoContentRequest) SetLabel(v string)`

SetLabel sets Label field to given value.

### HasLabel

`func (o *AddPartnerDemoContentRequest) HasLabel() bool`

HasLabel returns a boolean if a field has been set.

### SetLabelNil

`func (o *AddPartnerDemoContentRequest) SetLabelNil(b bool)`

 SetLabelNil sets the value for Label to be an explicit nil

### UnsetLabel
`func (o *AddPartnerDemoContentRequest) UnsetLabel()`

UnsetLabel ensures that no value is present for Label, not even an explicit nil
### GetPosition

`func (o *AddPartnerDemoContentRequest) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *AddPartnerDemoContentRequest) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *AddPartnerDemoContentRequest) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *AddPartnerDemoContentRequest) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### GetActive

`func (o *AddPartnerDemoContentRequest) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *AddPartnerDemoContentRequest) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *AddPartnerDemoContentRequest) SetActive(v bool)`

SetActive sets Active field to given value.

### HasActive

`func (o *AddPartnerDemoContentRequest) HasActive() bool`

HasActive returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


