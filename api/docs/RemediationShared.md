# RemediationShared

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Asset** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**ExpiresAt** | **time.Time** |  | 
**Impact** | Pointer to **string** |  | [optional] 
**Message** | Pointer to **string** |  | [optional] 
**Notes** | [**[]RemediationNote**](RemediationNote.md) |  | 
**Poc** | Pointer to **string** |  | [optional] 
**Recommendation** | Pointer to **string** |  | [optional] 
**Severity** | Pointer to **string** |  | [optional] 
**Status** | **string** |  | 
**Steps** | Pointer to **string** |  | [optional] 
**Title** | **string** |  | 

## Methods

### NewRemediationShared

`func NewRemediationShared(expiresAt time.Time, notes []RemediationNote, status string, title string, ) *RemediationShared`

NewRemediationShared instantiates a new RemediationShared object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRemediationSharedWithDefaults

`func NewRemediationSharedWithDefaults() *RemediationShared`

NewRemediationSharedWithDefaults instantiates a new RemediationShared object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAsset

`func (o *RemediationShared) GetAsset() string`

GetAsset returns the Asset field if non-nil, zero value otherwise.

### GetAssetOk

`func (o *RemediationShared) GetAssetOk() (*string, bool)`

GetAssetOk returns a tuple with the Asset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAsset

`func (o *RemediationShared) SetAsset(v string)`

SetAsset sets Asset field to given value.

### HasAsset

`func (o *RemediationShared) HasAsset() bool`

HasAsset returns a boolean if a field has been set.

### GetDescription

`func (o *RemediationShared) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *RemediationShared) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *RemediationShared) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *RemediationShared) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetExpiresAt

`func (o *RemediationShared) GetExpiresAt() time.Time`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *RemediationShared) GetExpiresAtOk() (*time.Time, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *RemediationShared) SetExpiresAt(v time.Time)`

SetExpiresAt sets ExpiresAt field to given value.


### GetImpact

`func (o *RemediationShared) GetImpact() string`

GetImpact returns the Impact field if non-nil, zero value otherwise.

### GetImpactOk

`func (o *RemediationShared) GetImpactOk() (*string, bool)`

GetImpactOk returns a tuple with the Impact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImpact

`func (o *RemediationShared) SetImpact(v string)`

SetImpact sets Impact field to given value.

### HasImpact

`func (o *RemediationShared) HasImpact() bool`

HasImpact returns a boolean if a field has been set.

### GetMessage

`func (o *RemediationShared) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *RemediationShared) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *RemediationShared) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *RemediationShared) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetNotes

`func (o *RemediationShared) GetNotes() []RemediationNote`

GetNotes returns the Notes field if non-nil, zero value otherwise.

### GetNotesOk

`func (o *RemediationShared) GetNotesOk() (*[]RemediationNote, bool)`

GetNotesOk returns a tuple with the Notes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotes

`func (o *RemediationShared) SetNotes(v []RemediationNote)`

SetNotes sets Notes field to given value.


### GetPoc

`func (o *RemediationShared) GetPoc() string`

GetPoc returns the Poc field if non-nil, zero value otherwise.

### GetPocOk

`func (o *RemediationShared) GetPocOk() (*string, bool)`

GetPocOk returns a tuple with the Poc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPoc

`func (o *RemediationShared) SetPoc(v string)`

SetPoc sets Poc field to given value.

### HasPoc

`func (o *RemediationShared) HasPoc() bool`

HasPoc returns a boolean if a field has been set.

### GetRecommendation

`func (o *RemediationShared) GetRecommendation() string`

GetRecommendation returns the Recommendation field if non-nil, zero value otherwise.

### GetRecommendationOk

`func (o *RemediationShared) GetRecommendationOk() (*string, bool)`

GetRecommendationOk returns a tuple with the Recommendation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecommendation

`func (o *RemediationShared) SetRecommendation(v string)`

SetRecommendation sets Recommendation field to given value.

### HasRecommendation

`func (o *RemediationShared) HasRecommendation() bool`

HasRecommendation returns a boolean if a field has been set.

### GetSeverity

`func (o *RemediationShared) GetSeverity() string`

GetSeverity returns the Severity field if non-nil, zero value otherwise.

### GetSeverityOk

`func (o *RemediationShared) GetSeverityOk() (*string, bool)`

GetSeverityOk returns a tuple with the Severity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverity

`func (o *RemediationShared) SetSeverity(v string)`

SetSeverity sets Severity field to given value.

### HasSeverity

`func (o *RemediationShared) HasSeverity() bool`

HasSeverity returns a boolean if a field has been set.

### GetStatus

`func (o *RemediationShared) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *RemediationShared) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *RemediationShared) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetSteps

`func (o *RemediationShared) GetSteps() string`

GetSteps returns the Steps field if non-nil, zero value otherwise.

### GetStepsOk

`func (o *RemediationShared) GetStepsOk() (*string, bool)`

GetStepsOk returns a tuple with the Steps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSteps

`func (o *RemediationShared) SetSteps(v string)`

SetSteps sets Steps field to given value.

### HasSteps

`func (o *RemediationShared) HasSteps() bool`

HasSteps returns a boolean if a field has been set.

### GetTitle

`func (o *RemediationShared) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *RemediationShared) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *RemediationShared) SetTitle(v string)`

SetTitle sets Title field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


