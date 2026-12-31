# RemediationNote

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Author** | Pointer to **string** |  | [optional] 
**Body** | **string** |  | 
**CreatedAt** | **time.Time** |  | 
**From** | **string** |  | 

## Methods

### NewRemediationNote

`func NewRemediationNote(body string, createdAt time.Time, from string, ) *RemediationNote`

NewRemediationNote instantiates a new RemediationNote object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRemediationNoteWithDefaults

`func NewRemediationNoteWithDefaults() *RemediationNote`

NewRemediationNoteWithDefaults instantiates a new RemediationNote object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuthor

`func (o *RemediationNote) GetAuthor() string`

GetAuthor returns the Author field if non-nil, zero value otherwise.

### GetAuthorOk

`func (o *RemediationNote) GetAuthorOk() (*string, bool)`

GetAuthorOk returns a tuple with the Author field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthor

`func (o *RemediationNote) SetAuthor(v string)`

SetAuthor sets Author field to given value.

### HasAuthor

`func (o *RemediationNote) HasAuthor() bool`

HasAuthor returns a boolean if a field has been set.

### GetBody

`func (o *RemediationNote) GetBody() string`

GetBody returns the Body field if non-nil, zero value otherwise.

### GetBodyOk

`func (o *RemediationNote) GetBodyOk() (*string, bool)`

GetBodyOk returns a tuple with the Body field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBody

`func (o *RemediationNote) SetBody(v string)`

SetBody sets Body field to given value.


### GetCreatedAt

`func (o *RemediationNote) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *RemediationNote) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *RemediationNote) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetFrom

`func (o *RemediationNote) GetFrom() string`

GetFrom returns the From field if non-nil, zero value otherwise.

### GetFromOk

`func (o *RemediationNote) GetFromOk() (*string, bool)`

GetFromOk returns a tuple with the From field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrom

`func (o *RemediationNote) SetFrom(v string)`

SetFrom sets From field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


