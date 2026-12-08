# CreateWidget201ResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Unique identifier for the widget. | [optional] 
**Name** | Pointer to **string** | Name of the widget. | [optional] 
**Description** | Pointer to **NullableString** | Description of the widget&#39;s purpose and functionality. | [optional] 
**Type** | Pointer to **string** | Type of widget (e.g., chart, form, gallery). | [optional] 
**Content** | Pointer to **map[string]interface{}** | Content configuration for the widget. | [optional] 
**IsPublic** | Pointer to **bool** | Whether the widget is publicly available. | [optional] 
**IsDraft** | Pointer to **bool** | Whether the widget is a draft. | [optional] 
**CreatedAt** | Pointer to **time.Time** | When the widget was created. | [optional] 
**UpdatedAt** | Pointer to **time.Time** | When the widget was last updated. | [optional] 
**ThumbnailUrl** | Pointer to **NullableString** | The widget&#39;s thumbnail: a picture of the widget, at a public address you can use as the &#x60;src&#x60; of an image. Widgetic makes it itself, a little after the widget&#39;s last build, when the widget has none. It is null until then, and for a widget that was never built. The address changes when the picture is replaced, so read it again rather than keeping it. Every composition made from the widget shows this same thumbnail. | [optional] 
**ThumbnailSvg** | Pointer to **NullableString** | A small line drawing of the widget, as an SVG on a 20 x 20 canvas (a few flat shapes only, one line of 1.33 drawn in currentColor, no script, style, text, link or image). Show it as a mask, 20 pixels wide, in the middle of the standard grey tile, in the darker grey. Widgetic draws it itself, a few minutes after the widget&#39;s last build, when the widget has none. It is null until then, for a widget that was never built and when the drawing could not be made, and a widget need not have one: when it is null, show &#x60;thumbnailUrl&#x60;. Every composition made from the widget shows this same drawing. | [optional] 
**CanvasId** | Pointer to **NullableString** | The canvas the widget is on. A canvas holds one widget. | [optional] 
**HasUnpublishedChanges** | Pointer to **bool** | True when the widget was published at least once and the latest saved commit differs from the published commit. Never-published drafts are false. | [optional] 
**PublishedAt** | Pointer to **NullableTime** | ISO timestamp of the last publish, or null when the widget was never published. | [optional] 
**OrganizationId** | Pointer to **NullableString** | Organization ID if created in an organization workspace. | [optional] 
**ManagedUserId** | Pointer to **NullableString** | The managed user the widget was made for, or null when it is your own. List one managed user&#39;s widgets with the &#x60;managedUserId&#x60; or &#x60;managedUserExternalId&#x60; query parameter of &#x60;getWidgets&#x60;. | [optional] 
**ManagedUserExternalId** | Pointer to **NullableString** | Your own id for that managed user (the &#x60;externalId&#x60; you registered it with). Only in the contents of a project of a partner&#39;s own workspace (&#x60;getProjectContents&#x60;); null for what is the account&#39;s own. | [optional] 
**Warnings** | Pointer to **[]string** | What did not go through, when the widget was created without all of its parts (for example, the canvas it sits on could not be told that this is its main widget). Absent when everything did. | [optional] 

## Methods

### NewCreateWidget201ResponseData

`func NewCreateWidget201ResponseData() *CreateWidget201ResponseData`

NewCreateWidget201ResponseData instantiates a new CreateWidget201ResponseData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateWidget201ResponseDataWithDefaults

`func NewCreateWidget201ResponseDataWithDefaults() *CreateWidget201ResponseData`

NewCreateWidget201ResponseDataWithDefaults instantiates a new CreateWidget201ResponseData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CreateWidget201ResponseData) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreateWidget201ResponseData) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreateWidget201ResponseData) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *CreateWidget201ResponseData) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *CreateWidget201ResponseData) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateWidget201ResponseData) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateWidget201ResponseData) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *CreateWidget201ResponseData) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *CreateWidget201ResponseData) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreateWidget201ResponseData) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreateWidget201ResponseData) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *CreateWidget201ResponseData) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *CreateWidget201ResponseData) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *CreateWidget201ResponseData) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetType

`func (o *CreateWidget201ResponseData) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CreateWidget201ResponseData) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CreateWidget201ResponseData) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *CreateWidget201ResponseData) HasType() bool`

HasType returns a boolean if a field has been set.

### GetContent

`func (o *CreateWidget201ResponseData) GetContent() map[string]interface{}`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *CreateWidget201ResponseData) GetContentOk() (*map[string]interface{}, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *CreateWidget201ResponseData) SetContent(v map[string]interface{})`

SetContent sets Content field to given value.

### HasContent

`func (o *CreateWidget201ResponseData) HasContent() bool`

HasContent returns a boolean if a field has been set.

### GetIsPublic

`func (o *CreateWidget201ResponseData) GetIsPublic() bool`

GetIsPublic returns the IsPublic field if non-nil, zero value otherwise.

### GetIsPublicOk

`func (o *CreateWidget201ResponseData) GetIsPublicOk() (*bool, bool)`

GetIsPublicOk returns a tuple with the IsPublic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsPublic

`func (o *CreateWidget201ResponseData) SetIsPublic(v bool)`

SetIsPublic sets IsPublic field to given value.

### HasIsPublic

`func (o *CreateWidget201ResponseData) HasIsPublic() bool`

HasIsPublic returns a boolean if a field has been set.

### GetIsDraft

`func (o *CreateWidget201ResponseData) GetIsDraft() bool`

GetIsDraft returns the IsDraft field if non-nil, zero value otherwise.

### GetIsDraftOk

`func (o *CreateWidget201ResponseData) GetIsDraftOk() (*bool, bool)`

GetIsDraftOk returns a tuple with the IsDraft field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDraft

`func (o *CreateWidget201ResponseData) SetIsDraft(v bool)`

SetIsDraft sets IsDraft field to given value.

### HasIsDraft

`func (o *CreateWidget201ResponseData) HasIsDraft() bool`

HasIsDraft returns a boolean if a field has been set.

### GetCreatedAt

`func (o *CreateWidget201ResponseData) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CreateWidget201ResponseData) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CreateWidget201ResponseData) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *CreateWidget201ResponseData) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *CreateWidget201ResponseData) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *CreateWidget201ResponseData) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *CreateWidget201ResponseData) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *CreateWidget201ResponseData) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetThumbnailUrl

`func (o *CreateWidget201ResponseData) GetThumbnailUrl() string`

GetThumbnailUrl returns the ThumbnailUrl field if non-nil, zero value otherwise.

### GetThumbnailUrlOk

`func (o *CreateWidget201ResponseData) GetThumbnailUrlOk() (*string, bool)`

GetThumbnailUrlOk returns a tuple with the ThumbnailUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnailUrl

`func (o *CreateWidget201ResponseData) SetThumbnailUrl(v string)`

SetThumbnailUrl sets ThumbnailUrl field to given value.

### HasThumbnailUrl

`func (o *CreateWidget201ResponseData) HasThumbnailUrl() bool`

HasThumbnailUrl returns a boolean if a field has been set.

### SetThumbnailUrlNil

`func (o *CreateWidget201ResponseData) SetThumbnailUrlNil(b bool)`

 SetThumbnailUrlNil sets the value for ThumbnailUrl to be an explicit nil

### UnsetThumbnailUrl
`func (o *CreateWidget201ResponseData) UnsetThumbnailUrl()`

UnsetThumbnailUrl ensures that no value is present for ThumbnailUrl, not even an explicit nil
### GetThumbnailSvg

`func (o *CreateWidget201ResponseData) GetThumbnailSvg() string`

GetThumbnailSvg returns the ThumbnailSvg field if non-nil, zero value otherwise.

### GetThumbnailSvgOk

`func (o *CreateWidget201ResponseData) GetThumbnailSvgOk() (*string, bool)`

GetThumbnailSvgOk returns a tuple with the ThumbnailSvg field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnailSvg

`func (o *CreateWidget201ResponseData) SetThumbnailSvg(v string)`

SetThumbnailSvg sets ThumbnailSvg field to given value.

### HasThumbnailSvg

`func (o *CreateWidget201ResponseData) HasThumbnailSvg() bool`

HasThumbnailSvg returns a boolean if a field has been set.

### SetThumbnailSvgNil

`func (o *CreateWidget201ResponseData) SetThumbnailSvgNil(b bool)`

 SetThumbnailSvgNil sets the value for ThumbnailSvg to be an explicit nil

### UnsetThumbnailSvg
`func (o *CreateWidget201ResponseData) UnsetThumbnailSvg()`

UnsetThumbnailSvg ensures that no value is present for ThumbnailSvg, not even an explicit nil
### GetCanvasId

`func (o *CreateWidget201ResponseData) GetCanvasId() string`

GetCanvasId returns the CanvasId field if non-nil, zero value otherwise.

### GetCanvasIdOk

`func (o *CreateWidget201ResponseData) GetCanvasIdOk() (*string, bool)`

GetCanvasIdOk returns a tuple with the CanvasId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanvasId

`func (o *CreateWidget201ResponseData) SetCanvasId(v string)`

SetCanvasId sets CanvasId field to given value.

### HasCanvasId

`func (o *CreateWidget201ResponseData) HasCanvasId() bool`

HasCanvasId returns a boolean if a field has been set.

### SetCanvasIdNil

`func (o *CreateWidget201ResponseData) SetCanvasIdNil(b bool)`

 SetCanvasIdNil sets the value for CanvasId to be an explicit nil

### UnsetCanvasId
`func (o *CreateWidget201ResponseData) UnsetCanvasId()`

UnsetCanvasId ensures that no value is present for CanvasId, not even an explicit nil
### GetHasUnpublishedChanges

`func (o *CreateWidget201ResponseData) GetHasUnpublishedChanges() bool`

GetHasUnpublishedChanges returns the HasUnpublishedChanges field if non-nil, zero value otherwise.

### GetHasUnpublishedChangesOk

`func (o *CreateWidget201ResponseData) GetHasUnpublishedChangesOk() (*bool, bool)`

GetHasUnpublishedChangesOk returns a tuple with the HasUnpublishedChanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasUnpublishedChanges

`func (o *CreateWidget201ResponseData) SetHasUnpublishedChanges(v bool)`

SetHasUnpublishedChanges sets HasUnpublishedChanges field to given value.

### HasHasUnpublishedChanges

`func (o *CreateWidget201ResponseData) HasHasUnpublishedChanges() bool`

HasHasUnpublishedChanges returns a boolean if a field has been set.

### GetPublishedAt

`func (o *CreateWidget201ResponseData) GetPublishedAt() time.Time`

GetPublishedAt returns the PublishedAt field if non-nil, zero value otherwise.

### GetPublishedAtOk

`func (o *CreateWidget201ResponseData) GetPublishedAtOk() (*time.Time, bool)`

GetPublishedAtOk returns a tuple with the PublishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedAt

`func (o *CreateWidget201ResponseData) SetPublishedAt(v time.Time)`

SetPublishedAt sets PublishedAt field to given value.

### HasPublishedAt

`func (o *CreateWidget201ResponseData) HasPublishedAt() bool`

HasPublishedAt returns a boolean if a field has been set.

### SetPublishedAtNil

`func (o *CreateWidget201ResponseData) SetPublishedAtNil(b bool)`

 SetPublishedAtNil sets the value for PublishedAt to be an explicit nil

### UnsetPublishedAt
`func (o *CreateWidget201ResponseData) UnsetPublishedAt()`

UnsetPublishedAt ensures that no value is present for PublishedAt, not even an explicit nil
### GetOrganizationId

`func (o *CreateWidget201ResponseData) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *CreateWidget201ResponseData) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *CreateWidget201ResponseData) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.

### HasOrganizationId

`func (o *CreateWidget201ResponseData) HasOrganizationId() bool`

HasOrganizationId returns a boolean if a field has been set.

### SetOrganizationIdNil

`func (o *CreateWidget201ResponseData) SetOrganizationIdNil(b bool)`

 SetOrganizationIdNil sets the value for OrganizationId to be an explicit nil

### UnsetOrganizationId
`func (o *CreateWidget201ResponseData) UnsetOrganizationId()`

UnsetOrganizationId ensures that no value is present for OrganizationId, not even an explicit nil
### GetManagedUserId

`func (o *CreateWidget201ResponseData) GetManagedUserId() string`

GetManagedUserId returns the ManagedUserId field if non-nil, zero value otherwise.

### GetManagedUserIdOk

`func (o *CreateWidget201ResponseData) GetManagedUserIdOk() (*string, bool)`

GetManagedUserIdOk returns a tuple with the ManagedUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagedUserId

`func (o *CreateWidget201ResponseData) SetManagedUserId(v string)`

SetManagedUserId sets ManagedUserId field to given value.

### HasManagedUserId

`func (o *CreateWidget201ResponseData) HasManagedUserId() bool`

HasManagedUserId returns a boolean if a field has been set.

### SetManagedUserIdNil

`func (o *CreateWidget201ResponseData) SetManagedUserIdNil(b bool)`

 SetManagedUserIdNil sets the value for ManagedUserId to be an explicit nil

### UnsetManagedUserId
`func (o *CreateWidget201ResponseData) UnsetManagedUserId()`

UnsetManagedUserId ensures that no value is present for ManagedUserId, not even an explicit nil
### GetManagedUserExternalId

`func (o *CreateWidget201ResponseData) GetManagedUserExternalId() string`

GetManagedUserExternalId returns the ManagedUserExternalId field if non-nil, zero value otherwise.

### GetManagedUserExternalIdOk

`func (o *CreateWidget201ResponseData) GetManagedUserExternalIdOk() (*string, bool)`

GetManagedUserExternalIdOk returns a tuple with the ManagedUserExternalId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagedUserExternalId

`func (o *CreateWidget201ResponseData) SetManagedUserExternalId(v string)`

SetManagedUserExternalId sets ManagedUserExternalId field to given value.

### HasManagedUserExternalId

`func (o *CreateWidget201ResponseData) HasManagedUserExternalId() bool`

HasManagedUserExternalId returns a boolean if a field has been set.

### SetManagedUserExternalIdNil

`func (o *CreateWidget201ResponseData) SetManagedUserExternalIdNil(b bool)`

 SetManagedUserExternalIdNil sets the value for ManagedUserExternalId to be an explicit nil

### UnsetManagedUserExternalId
`func (o *CreateWidget201ResponseData) UnsetManagedUserExternalId()`

UnsetManagedUserExternalId ensures that no value is present for ManagedUserExternalId, not even an explicit nil
### GetWarnings

`func (o *CreateWidget201ResponseData) GetWarnings() []string`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *CreateWidget201ResponseData) GetWarningsOk() (*[]string, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *CreateWidget201ResponseData) SetWarnings(v []string)`

SetWarnings sets Warnings field to given value.

### HasWarnings

`func (o *CreateWidget201ResponseData) HasWarnings() bool`

HasWarnings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


