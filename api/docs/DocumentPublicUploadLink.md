# DocumentPublicUploadLink

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Expires** | **time.Time** |  | 
**Label** | **string** |  | 
**MaxSize** | **int32** |  | 
**Organization** | **string** |  | 

## Methods

### NewDocumentPublicUploadLink

`func NewDocumentPublicUploadLink(expires time.Time, label string, maxSize int32, organization string, ) *DocumentPublicUploadLink`

NewDocumentPublicUploadLink instantiates a new DocumentPublicUploadLink object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDocumentPublicUploadLinkWithDefaults

`func NewDocumentPublicUploadLinkWithDefaults() *DocumentPublicUploadLink`

NewDocumentPublicUploadLinkWithDefaults instantiates a new DocumentPublicUploadLink object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetExpires

`func (o *DocumentPublicUploadLink) GetExpires() time.Time`

GetExpires returns the Expires field if non-nil, zero value otherwise.

### GetExpiresOk

`func (o *DocumentPublicUploadLink) GetExpiresOk() (*time.Time, bool)`

GetExpiresOk returns a tuple with the Expires field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpires

`func (o *DocumentPublicUploadLink) SetExpires(v time.Time)`

SetExpires sets Expires field to given value.


### GetLabel

`func (o *DocumentPublicUploadLink) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *DocumentPublicUploadLink) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *DocumentPublicUploadLink) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetMaxSize

`func (o *DocumentPublicUploadLink) GetMaxSize() int32`

GetMaxSize returns the MaxSize field if non-nil, zero value otherwise.

### GetMaxSizeOk

`func (o *DocumentPublicUploadLink) GetMaxSizeOk() (*int32, bool)`

GetMaxSizeOk returns a tuple with the MaxSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxSize

`func (o *DocumentPublicUploadLink) SetMaxSize(v int32)`

SetMaxSize sets MaxSize field to given value.


### GetOrganization

`func (o *DocumentPublicUploadLink) GetOrganization() string`

GetOrganization returns the Organization field if non-nil, zero value otherwise.

### GetOrganizationOk

`func (o *DocumentPublicUploadLink) GetOrganizationOk() (*string, bool)`

GetOrganizationOk returns a tuple with the Organization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganization

`func (o *DocumentPublicUploadLink) SetOrganization(v string)`

SetOrganization sets Organization field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


