# DocumentSharedExport

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ExpiresAt** | **time.Time** |  | 
**FileName** | **string** |  | 
**Organization** | **string** |  | 
**Size** | **int32** |  | 

## Methods

### NewDocumentSharedExport

`func NewDocumentSharedExport(expiresAt time.Time, fileName string, organization string, size int32, ) *DocumentSharedExport`

NewDocumentSharedExport instantiates a new DocumentSharedExport object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDocumentSharedExportWithDefaults

`func NewDocumentSharedExportWithDefaults() *DocumentSharedExport`

NewDocumentSharedExportWithDefaults instantiates a new DocumentSharedExport object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetExpiresAt

`func (o *DocumentSharedExport) GetExpiresAt() time.Time`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *DocumentSharedExport) GetExpiresAtOk() (*time.Time, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *DocumentSharedExport) SetExpiresAt(v time.Time)`

SetExpiresAt sets ExpiresAt field to given value.


### GetFileName

`func (o *DocumentSharedExport) GetFileName() string`

GetFileName returns the FileName field if non-nil, zero value otherwise.

### GetFileNameOk

`func (o *DocumentSharedExport) GetFileNameOk() (*string, bool)`

GetFileNameOk returns a tuple with the FileName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFileName

`func (o *DocumentSharedExport) SetFileName(v string)`

SetFileName sets FileName field to given value.


### GetOrganization

`func (o *DocumentSharedExport) GetOrganization() string`

GetOrganization returns the Organization field if non-nil, zero value otherwise.

### GetOrganizationOk

`func (o *DocumentSharedExport) GetOrganizationOk() (*string, bool)`

GetOrganizationOk returns a tuple with the Organization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganization

`func (o *DocumentSharedExport) SetOrganization(v string)`

SetOrganization sets Organization field to given value.


### GetSize

`func (o *DocumentSharedExport) GetSize() int32`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *DocumentSharedExport) GetSizeOk() (*int32, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *DocumentSharedExport) SetSize(v int32)`

SetSize sets Size field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


