# MessagePushDevice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreatedAt** | **time.Time** |  | 
**Id** | **int32** |  | 
**LastError** | Pointer to **string** |  | [optional] 
**LastSent** | Pointer to **time.Time** |  | [optional] 
**Name** | **string** |  | 

## Methods

### NewMessagePushDevice

`func NewMessagePushDevice(createdAt time.Time, id int32, name string, ) *MessagePushDevice`

NewMessagePushDevice instantiates a new MessagePushDevice object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMessagePushDeviceWithDefaults

`func NewMessagePushDeviceWithDefaults() *MessagePushDevice`

NewMessagePushDeviceWithDefaults instantiates a new MessagePushDevice object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCreatedAt

`func (o *MessagePushDevice) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *MessagePushDevice) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *MessagePushDevice) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetId

`func (o *MessagePushDevice) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MessagePushDevice) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MessagePushDevice) SetId(v int32)`

SetId sets Id field to given value.


### GetLastError

`func (o *MessagePushDevice) GetLastError() string`

GetLastError returns the LastError field if non-nil, zero value otherwise.

### GetLastErrorOk

`func (o *MessagePushDevice) GetLastErrorOk() (*string, bool)`

GetLastErrorOk returns a tuple with the LastError field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastError

`func (o *MessagePushDevice) SetLastError(v string)`

SetLastError sets LastError field to given value.

### HasLastError

`func (o *MessagePushDevice) HasLastError() bool`

HasLastError returns a boolean if a field has been set.

### GetLastSent

`func (o *MessagePushDevice) GetLastSent() time.Time`

GetLastSent returns the LastSent field if non-nil, zero value otherwise.

### GetLastSentOk

`func (o *MessagePushDevice) GetLastSentOk() (*time.Time, bool)`

GetLastSentOk returns a tuple with the LastSent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSent

`func (o *MessagePushDevice) SetLastSent(v time.Time)`

SetLastSent sets LastSent field to given value.

### HasLastSent

`func (o *MessagePushDevice) HasLastSent() bool`

HasLastSent returns a boolean if a field has been set.

### GetName

`func (o *MessagePushDevice) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *MessagePushDevice) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *MessagePushDevice) SetName(v string)`

SetName sets Name field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


