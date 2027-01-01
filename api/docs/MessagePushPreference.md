# MessagePushPreference

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Audience** | **string** |  | 
**Kind** | **string** |  | 
**Push** | **bool** |  | 

## Methods

### NewMessagePushPreference

`func NewMessagePushPreference(audience string, kind string, push bool, ) *MessagePushPreference`

NewMessagePushPreference instantiates a new MessagePushPreference object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMessagePushPreferenceWithDefaults

`func NewMessagePushPreferenceWithDefaults() *MessagePushPreference`

NewMessagePushPreferenceWithDefaults instantiates a new MessagePushPreference object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAudience

`func (o *MessagePushPreference) GetAudience() string`

GetAudience returns the Audience field if non-nil, zero value otherwise.

### GetAudienceOk

`func (o *MessagePushPreference) GetAudienceOk() (*string, bool)`

GetAudienceOk returns a tuple with the Audience field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAudience

`func (o *MessagePushPreference) SetAudience(v string)`

SetAudience sets Audience field to given value.


### GetKind

`func (o *MessagePushPreference) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *MessagePushPreference) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *MessagePushPreference) SetKind(v string)`

SetKind sets Kind field to given value.


### GetPush

`func (o *MessagePushPreference) GetPush() bool`

GetPush returns the Push field if non-nil, zero value otherwise.

### GetPushOk

`func (o *MessagePushPreference) GetPushOk() (*bool, bool)`

GetPushOk returns a tuple with the Push field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPush

`func (o *MessagePushPreference) SetPush(v bool)`

SetPush sets Push field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


