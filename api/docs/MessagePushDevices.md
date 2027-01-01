# MessagePushDevices

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]MessagePushDevice**](MessagePushDevice.md) |  | 
**VapidPublicKey** | **string** |  | 

## Methods

### NewMessagePushDevices

`func NewMessagePushDevices(items []MessagePushDevice, vapidPublicKey string, ) *MessagePushDevices`

NewMessagePushDevices instantiates a new MessagePushDevices object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMessagePushDevicesWithDefaults

`func NewMessagePushDevicesWithDefaults() *MessagePushDevices`

NewMessagePushDevicesWithDefaults instantiates a new MessagePushDevices object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *MessagePushDevices) GetItems() []MessagePushDevice`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *MessagePushDevices) GetItemsOk() (*[]MessagePushDevice, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *MessagePushDevices) SetItems(v []MessagePushDevice)`

SetItems sets Items field to given value.


### GetVapidPublicKey

`func (o *MessagePushDevices) GetVapidPublicKey() string`

GetVapidPublicKey returns the VapidPublicKey field if non-nil, zero value otherwise.

### GetVapidPublicKeyOk

`func (o *MessagePushDevices) GetVapidPublicKeyOk() (*string, bool)`

GetVapidPublicKeyOk returns a tuple with the VapidPublicKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVapidPublicKey

`func (o *MessagePushDevices) SetVapidPublicKey(v string)`

SetVapidPublicKey sets VapidPublicKey field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


