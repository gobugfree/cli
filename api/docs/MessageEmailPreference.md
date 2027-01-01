# MessageEmailPreference

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Audience** | **string** |  | 
**Email** | **bool** |  | 
**Kind** | **string** |  | 
**Push** | **bool** |  | 

## Methods

### NewMessageEmailPreference

`func NewMessageEmailPreference(audience string, email bool, kind string, push bool, ) *MessageEmailPreference`

NewMessageEmailPreference instantiates a new MessageEmailPreference object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMessageEmailPreferenceWithDefaults

`func NewMessageEmailPreferenceWithDefaults() *MessageEmailPreference`

NewMessageEmailPreferenceWithDefaults instantiates a new MessageEmailPreference object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAudience

`func (o *MessageEmailPreference) GetAudience() string`

GetAudience returns the Audience field if non-nil, zero value otherwise.

### GetAudienceOk

`func (o *MessageEmailPreference) GetAudienceOk() (*string, bool)`

GetAudienceOk returns a tuple with the Audience field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAudience

`func (o *MessageEmailPreference) SetAudience(v string)`

SetAudience sets Audience field to given value.


### GetEmail

`func (o *MessageEmailPreference) GetEmail() bool`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *MessageEmailPreference) GetEmailOk() (*bool, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *MessageEmailPreference) SetEmail(v bool)`

SetEmail sets Email field to given value.


### GetKind

`func (o *MessageEmailPreference) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *MessageEmailPreference) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *MessageEmailPreference) SetKind(v string)`

SetKind sets Kind field to given value.


### GetPush

`func (o *MessageEmailPreference) GetPush() bool`

GetPush returns the Push field if non-nil, zero value otherwise.

### GetPushOk

`func (o *MessageEmailPreference) GetPushOk() (*bool, bool)`

GetPushOk returns a tuple with the Push field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPush

`func (o *MessageEmailPreference) SetPush(v bool)`

SetPush sets Push field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


