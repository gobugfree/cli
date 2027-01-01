# \NotificationsAPI

All URIs are relative to *https://app.gobugfree.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetNotifications**](NotificationsAPI.md#GetNotifications) | **Get** /notifications | The user&#39;s notifications, newest first, a page at a time
[**GetNotificationsByNotificationId**](NotificationsAPI.md#GetNotificationsByNotificationId) | **Get** /notifications/{notification_id} | Open one notification: marks it read and forwards to its entity; 404 for other users&#39; notifications (ADR-0009)
[**GetNotificationsPreferences**](NotificationsAPI.md#GetNotificationsPreferences) | **Get** /notifications/preferences | The user&#39;s email notification switches, one per notification kind
[**GetNotificationsPush**](NotificationsAPI.md#GetNotificationsPush) | **Get** /notifications/push | The devices the user receives push messages on, and the key a browser subscribes with
[**PostNotificationsPreferences**](NotificationsAPI.md#PostNotificationsPreferences) | **Post** /notifications/preferences | Switch the user&#39;s email notifications per kind
[**PostNotificationsPush**](NotificationsAPI.md#PostNotificationsPush) | **Post** /notifications/push | Turn on push messages on a device
[**PostNotificationsPushDelete**](NotificationsAPI.md#PostNotificationsPushDelete) | **Post** /notifications/push/{subscription_id}/delete | Remove one of the user&#39;s push devices; 404 for other users&#39; devices
[**PostNotificationsPushPreferences**](NotificationsAPI.md#PostNotificationsPushPreferences) | **Post** /notifications/push/preferences | Switch the user&#39;s push messages per kind
[**PostNotificationsPushRenew**](NotificationsAPI.md#PostNotificationsPushRenew) | **Post** /notifications/push/renew | Keep a push device whose browser got a new subscription
[**PostNotificationsPushTest**](NotificationsAPI.md#PostNotificationsPushTest) | **Post** /notifications/push/{subscription_id}/test | Send a test push message to one of the user&#39;s devices; refused within a minute of the last
[**PostNotificationsRead**](NotificationsAPI.md#PostNotificationsRead) | **Post** /notifications/{notification_id}/read | Mark one notification of the user as read; 404 for other users&#39; notifications
[**PostNotificationsReadAll**](NotificationsAPI.md#PostNotificationsReadAll) | **Post** /notifications/read-all | Mark every notification of the user as read



## GetNotifications

> MessageNotificationPage GetNotifications(ctx).Before(before).Execute()

The user's notifications, newest first, a page at a time



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/gobugfree/cli/v3/api"
)

func main() {
	before := "before_example" // string | Notification id: list the page older than it (the previous answer's next) (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetNotifications(context.Background()).Before(before).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetNotifications``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetNotifications`: MessageNotificationPage
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetNotifications`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetNotificationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **before** | **string** | Notification id: list the page older than it (the previous answer&#39;s next) | 

### Return type

[**MessageNotificationPage**](MessageNotificationPage.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetNotificationsByNotificationId

> GetNotificationsByNotificationId(ctx, notificationId).Execute()

Open one notification: marks it read and forwards to its entity; 404 for other users' notifications (ADR-0009)

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/gobugfree/cli/v3/api"
)

func main() {
	notificationId := "notificationId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.GetNotificationsByNotificationId(context.Background(), notificationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetNotificationsByNotificationId``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**notificationId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetNotificationsByNotificationIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetNotificationsPreferences

> MessageEmailPreferenceList GetNotificationsPreferences(ctx).Execute()

The user's email notification switches, one per notification kind

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/gobugfree/cli/v3/api"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetNotificationsPreferences(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetNotificationsPreferences``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetNotificationsPreferences`: MessageEmailPreferenceList
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetNotificationsPreferences`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetNotificationsPreferencesRequest struct via the builder pattern


### Return type

[**MessageEmailPreferenceList**](MessageEmailPreferenceList.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetNotificationsPush

> MessagePushDevices GetNotificationsPush(ctx).Execute()

The devices the user receives push messages on, and the key a browser subscribes with

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/gobugfree/cli/v3/api"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.GetNotificationsPush(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.GetNotificationsPush``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetNotificationsPush`: MessagePushDevices
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.GetNotificationsPush`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetNotificationsPushRequest struct via the builder pattern


### Return type

[**MessagePushDevices**](MessagePushDevices.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostNotificationsPreferences

> PostNotificationsPreferences(ctx).AvailabilityCertificateExpiring(availabilityCertificateExpiring).AvailabilityDomainExpiring(availabilityDomainExpiring).AvailabilityDown(availabilityDown).AvailabilityRecovered(availabilityRecovered).DeliverableReleased(deliverableReleased).EngagementRulesChanged(engagementRulesChanged).EngagementStatusChanged(engagementStatusChanged).ExposureLookalikeRegistered(exposureLookalikeRegistered).ExposureSubdomainsFound(exposureSubdomainsFound).ExposureSurfaceGrew(exposureSurfaceGrew).FindingsDueSoon(findingsDueSoon).FindingsExploited(findingsExploited).FindingsOverdue(findingsOverdue).GithubStopped(githubStopped).LocationOffline(locationOffline).LocationOnline(locationOnline).MonthlyReportReady(monthlyReportReady).OrgReportAwaitingFeedback(orgReportAwaitingFeedback).OrgReportCommentAdded(orgReportCommentAdded).OrgReportStatusChanged(orgReportStatusChanged).OrgReportSubmitted(orgReportSubmitted).OrganizationDomainProofFailing(organizationDomainProofFailing).OrganizationDomainProofLost(organizationDomainProofLost).OrganizationJoinDecided(organizationJoinDecided).OrganizationJoinRequested(organizationJoinRequested).ReportCommentAdded(reportCommentAdded).ReportInfoRequested(reportInfoRequested).ReportStatusChanged(reportStatusChanged).ScanFinished(scanFinished).ScanLateFinding(scanLateFinding).ScanReportPublished(scanReportPublished).ScanSchedulePaused(scanSchedulePaused).ScannerOutdated(scannerOutdated).UploadLinkReceived(uploadLinkReceived).VersionDecided(versionDecided).WeeklySummary(weeklySummary).Execute()

Switch the user's email notifications per kind

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/gobugfree/cli/v3/api"
)

func main() {
	availabilityCertificateExpiring := "availabilityCertificateExpiring_example" // string | Organization members: send \\\"on\\\" for email before a certificate ends that one of your availability checks sees, omit to switch it off (optional)
	availabilityDomainExpiring := "availabilityDomainExpiring_example" // string | Organization members: send \\\"on\\\" for email before the registration of a domain ends that one of your availability checks watches, omit to switch it off (optional)
	availabilityDown := "availabilityDown_example" // string | Organization members: send \\\"on\\\" for email when an availability check of your organization fails, omit to switch it off (optional)
	availabilityRecovered := "availabilityRecovered_example" // string | Organization members: send \\\"on\\\" for email when an availability check answers again after an incident, omit to switch it off (optional)
	deliverableReleased := "deliverableReleased_example" // string | Organization members: send \\\"on\\\" for email on released engagement deliverables, omit to switch it off (optional)
	engagementRulesChanged := "engagementRulesChanged_example" // string | Send \\\"on\\\" for email on program rule changes, omit to switch it off (optional)
	engagementStatusChanged := "engagementStatusChanged_example" // string | Send \\\"on\\\" for email on program status changes, omit to switch it off (optional)
	exposureLookalikeRegistered := "exposureLookalikeRegistered_example" // string | Organization members: send \\\"on\\\" for email when a domain that is easily taken for one of yours is registered, omit to switch it off (optional)
	exposureSubdomainsFound := "exposureSubdomainsFound_example" // string | Organization members: send \\\"on\\\" for email when a subdomain that was not listed before is found, omit to switch it off (optional)
	exposureSurfaceGrew := "exposureSurfaceGrew_example" // string | Organization members: send \\\"on\\\" for email when a new open port or a subdomain that can be taken over is found, omit to switch it off (optional)
	findingsDueSoon := "findingsDueSoon_example" // string | Organization members: send \\\"on\\\" for email when open findings are due in the next days, omit to switch it off (optional)
	findingsExploited := "findingsExploited_example" // string | Organization members: send \\\"on\\\" for email when the vulnerability behind an open finding is known to be exploited, omit to switch it off (optional)
	findingsOverdue := "findingsOverdue_example" // string | Organization members: send \\\"on\\\" for email when the deadline of open findings has passed, omit to switch it off (optional)
	githubStopped := "githubStopped_example" // string | Organization administrators: send \\\"on\\\" for email when a connected GitHub repository takes no issues any more, omit to switch it off (optional)
	locationOffline := "locationOffline_example" // string | Organization members: send \\\"on\\\" for email when one of your organization's own locations no longer answers, omit to switch it off (optional)
	locationOnline := "locationOnline_example" // string | Organization members: send \\\"on\\\" for email when one of your organization's own locations answers again, omit to switch it off (optional)
	monthlyReportReady := "monthlyReportReady_example" // string | Organization members: send \\\"on\\\" for email when the monthly report is ready, omit to switch it off (optional)
	orgReportAwaitingFeedback := "orgReportAwaitingFeedback_example" // string | Organization members: send \\\"on\\\" for email on reports awaiting your decision, omit to switch it off (optional)
	orgReportCommentAdded := "orgReportCommentAdded_example" // string | Organization members: send \\\"on\\\" for email on messages to you on program reports, omit to switch it off (optional)
	orgReportStatusChanged := "orgReportStatusChanged_example" // string | Organization members: send \\\"on\\\" for email on status changes of program reports, omit to switch it off (optional)
	orgReportSubmitted := "orgReportSubmitted_example" // string | Organization members: send \\\"on\\\" for email on new reports to your programs, omit to switch it off (optional)
	organizationDomainProofFailing := "organizationDomainProofFailing_example" // string | Organization members: send \\\"on\\\" for email when the DNS record that proves one of your domains goes missing, omit to switch it off (optional)
	organizationDomainProofLost := "organizationDomainProofLost_example" // string | Organization members: send \\\"on\\\" for email when the proof of one of your domains has ended, omit to switch it off (optional)
	organizationJoinDecided := "organizationJoinDecided_example" // string | Send \\\"on\\\" for email on decisions on your requests to join an organization, omit to switch it off (optional)
	organizationJoinRequested := "organizationJoinRequested_example" // string | Organization members: send \\\"on\\\" for email on join requests from your verified email domains, omit to switch it off (optional)
	reportCommentAdded := "reportCommentAdded_example" // string | Send \\\"on\\\" for email on new report comments, omit to switch it off (optional)
	reportInfoRequested := "reportInfoRequested_example" // string | Send \\\"on\\\" for email on information requests, omit to switch it off (optional)
	reportStatusChanged := "reportStatusChanged_example" // string | Send \\\"on\\\" for email on report status changes, omit to switch it off (optional)
	scanFinished := "scanFinished_example" // string | Organization members: send \\\"on\\\" for email when a scan of an asset has finished, omit to switch it off (optional)
	scanLateFinding := "scanLateFinding_example" // string | Organization members: send \\\"on\\\" for email when a weakness showed after an extended scan had finished, omit to switch it off (optional)
	scanReportPublished := "scanReportPublished_example" // string | Organization members: send \\\"on\\\" for email on new scan reports, omit to switch it off (optional)
	scanSchedulePaused := "scanSchedulePaused_example" // string | Organization administrators: send \\\"on\\\" for email when the planned scans of an asset are paused, omit to switch it off (optional)
	scannerOutdated := "scannerOutdated_example" // string | Organization members: send \\\"on\\\" for email when one of your organization's own scanners needs an update, omit to switch it off (optional)
	uploadLinkReceived := "uploadLinkReceived_example" // string | Organization members: send \\\"on\\\" for email on files that arrive through your upload links, omit to switch it off (optional)
	versionDecided := "versionDecided_example" // string | Send \\\"on\\\" for email on content review decisions (a program, the organization profile, an asset), omit to switch it off (optional)
	weeklySummary := "weeklySummary_example" // string | Organization members: send \\\"on\\\" for the weekly security summary by email, omit to switch it off (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.PostNotificationsPreferences(context.Background()).AvailabilityCertificateExpiring(availabilityCertificateExpiring).AvailabilityDomainExpiring(availabilityDomainExpiring).AvailabilityDown(availabilityDown).AvailabilityRecovered(availabilityRecovered).DeliverableReleased(deliverableReleased).EngagementRulesChanged(engagementRulesChanged).EngagementStatusChanged(engagementStatusChanged).ExposureLookalikeRegistered(exposureLookalikeRegistered).ExposureSubdomainsFound(exposureSubdomainsFound).ExposureSurfaceGrew(exposureSurfaceGrew).FindingsDueSoon(findingsDueSoon).FindingsExploited(findingsExploited).FindingsOverdue(findingsOverdue).GithubStopped(githubStopped).LocationOffline(locationOffline).LocationOnline(locationOnline).MonthlyReportReady(monthlyReportReady).OrgReportAwaitingFeedback(orgReportAwaitingFeedback).OrgReportCommentAdded(orgReportCommentAdded).OrgReportStatusChanged(orgReportStatusChanged).OrgReportSubmitted(orgReportSubmitted).OrganizationDomainProofFailing(organizationDomainProofFailing).OrganizationDomainProofLost(organizationDomainProofLost).OrganizationJoinDecided(organizationJoinDecided).OrganizationJoinRequested(organizationJoinRequested).ReportCommentAdded(reportCommentAdded).ReportInfoRequested(reportInfoRequested).ReportStatusChanged(reportStatusChanged).ScanFinished(scanFinished).ScanLateFinding(scanLateFinding).ScanReportPublished(scanReportPublished).ScanSchedulePaused(scanSchedulePaused).ScannerOutdated(scannerOutdated).UploadLinkReceived(uploadLinkReceived).VersionDecided(versionDecided).WeeklySummary(weeklySummary).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.PostNotificationsPreferences``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPostNotificationsPreferencesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **availabilityCertificateExpiring** | **string** | Organization members: send \\\&quot;on\\\&quot; for email before a certificate ends that one of your availability checks sees, omit to switch it off | 
 **availabilityDomainExpiring** | **string** | Organization members: send \\\&quot;on\\\&quot; for email before the registration of a domain ends that one of your availability checks watches, omit to switch it off | 
 **availabilityDown** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when an availability check of your organization fails, omit to switch it off | 
 **availabilityRecovered** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when an availability check answers again after an incident, omit to switch it off | 
 **deliverableReleased** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on released engagement deliverables, omit to switch it off | 
 **engagementRulesChanged** | **string** | Send \\\&quot;on\\\&quot; for email on program rule changes, omit to switch it off | 
 **engagementStatusChanged** | **string** | Send \\\&quot;on\\\&quot; for email on program status changes, omit to switch it off | 
 **exposureLookalikeRegistered** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when a domain that is easily taken for one of yours is registered, omit to switch it off | 
 **exposureSubdomainsFound** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when a subdomain that was not listed before is found, omit to switch it off | 
 **exposureSurfaceGrew** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when a new open port or a subdomain that can be taken over is found, omit to switch it off | 
 **findingsDueSoon** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when open findings are due in the next days, omit to switch it off | 
 **findingsExploited** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when the vulnerability behind an open finding is known to be exploited, omit to switch it off | 
 **findingsOverdue** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when the deadline of open findings has passed, omit to switch it off | 
 **githubStopped** | **string** | Organization administrators: send \\\&quot;on\\\&quot; for email when a connected GitHub repository takes no issues any more, omit to switch it off | 
 **locationOffline** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when one of your organization&#39;s own locations no longer answers, omit to switch it off | 
 **locationOnline** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when one of your organization&#39;s own locations answers again, omit to switch it off | 
 **monthlyReportReady** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when the monthly report is ready, omit to switch it off | 
 **orgReportAwaitingFeedback** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on reports awaiting your decision, omit to switch it off | 
 **orgReportCommentAdded** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on messages to you on program reports, omit to switch it off | 
 **orgReportStatusChanged** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on status changes of program reports, omit to switch it off | 
 **orgReportSubmitted** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on new reports to your programs, omit to switch it off | 
 **organizationDomainProofFailing** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when the DNS record that proves one of your domains goes missing, omit to switch it off | 
 **organizationDomainProofLost** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when the proof of one of your domains has ended, omit to switch it off | 
 **organizationJoinDecided** | **string** | Send \\\&quot;on\\\&quot; for email on decisions on your requests to join an organization, omit to switch it off | 
 **organizationJoinRequested** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on join requests from your verified email domains, omit to switch it off | 
 **reportCommentAdded** | **string** | Send \\\&quot;on\\\&quot; for email on new report comments, omit to switch it off | 
 **reportInfoRequested** | **string** | Send \\\&quot;on\\\&quot; for email on information requests, omit to switch it off | 
 **reportStatusChanged** | **string** | Send \\\&quot;on\\\&quot; for email on report status changes, omit to switch it off | 
 **scanFinished** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when a scan of an asset has finished, omit to switch it off | 
 **scanLateFinding** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when a weakness showed after an extended scan had finished, omit to switch it off | 
 **scanReportPublished** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on new scan reports, omit to switch it off | 
 **scanSchedulePaused** | **string** | Organization administrators: send \\\&quot;on\\\&quot; for email when the planned scans of an asset are paused, omit to switch it off | 
 **scannerOutdated** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when one of your organization&#39;s own scanners needs an update, omit to switch it off | 
 **uploadLinkReceived** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on files that arrive through your upload links, omit to switch it off | 
 **versionDecided** | **string** | Send \\\&quot;on\\\&quot; for email on content review decisions (a program, the organization profile, an asset), omit to switch it off | 
 **weeklySummary** | **string** | Organization members: send \\\&quot;on\\\&quot; for the weekly security summary by email, omit to switch it off | 

### Return type

 (empty response body)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostNotificationsPush

> MessagePushDevice PostNotificationsPush(ctx).Auth(auth).Endpoint(endpoint).Name(name).P256dh(p256dh).VapidKey(vapidKey).Execute()

Turn on push messages on a device



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/gobugfree/cli/v3/api"
)

func main() {
	auth := "auth_example" // string | 
	endpoint := "endpoint_example" // string | 
	name := "name_example" // string | 
	p256dh := "p256dh_example" // string | 
	vapidKey := "vapidKey_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.PostNotificationsPush(context.Background()).Auth(auth).Endpoint(endpoint).Name(name).P256dh(p256dh).VapidKey(vapidKey).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.PostNotificationsPush``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PostNotificationsPush`: MessagePushDevice
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.PostNotificationsPush`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPostNotificationsPushRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **auth** | **string** |  | 
 **endpoint** | **string** |  | 
 **name** | **string** |  | 
 **p256dh** | **string** |  | 
 **vapidKey** | **string** |  | 

### Return type

[**MessagePushDevice**](MessagePushDevice.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostNotificationsPushDelete

> PostNotificationsPushDelete(ctx, subscriptionId).Execute()

Remove one of the user's push devices; 404 for other users' devices

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/gobugfree/cli/v3/api"
)

func main() {
	subscriptionId := "subscriptionId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.PostNotificationsPushDelete(context.Background(), subscriptionId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.PostNotificationsPushDelete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**subscriptionId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiPostNotificationsPushDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostNotificationsPushPreferences

> MessagePushPreferenceList PostNotificationsPushPreferences(ctx).AvailabilityCertificateExpiring(availabilityCertificateExpiring).AvailabilityDomainExpiring(availabilityDomainExpiring).AvailabilityDown(availabilityDown).AvailabilityRecovered(availabilityRecovered).DeliverableReleased(deliverableReleased).EngagementRulesChanged(engagementRulesChanged).EngagementStatusChanged(engagementStatusChanged).ExposureLookalikeRegistered(exposureLookalikeRegistered).ExposureSubdomainsFound(exposureSubdomainsFound).ExposureSurfaceGrew(exposureSurfaceGrew).FindingsDueSoon(findingsDueSoon).FindingsExploited(findingsExploited).FindingsOverdue(findingsOverdue).GithubStopped(githubStopped).LocationOffline(locationOffline).LocationOnline(locationOnline).MonthlyReportReady(monthlyReportReady).OrgReportAwaitingFeedback(orgReportAwaitingFeedback).OrgReportCommentAdded(orgReportCommentAdded).OrgReportStatusChanged(orgReportStatusChanged).OrgReportSubmitted(orgReportSubmitted).OrganizationDomainProofFailing(organizationDomainProofFailing).OrganizationDomainProofLost(organizationDomainProofLost).OrganizationJoinDecided(organizationJoinDecided).OrganizationJoinRequested(organizationJoinRequested).ReportCommentAdded(reportCommentAdded).ReportInfoRequested(reportInfoRequested).ReportStatusChanged(reportStatusChanged).ScanFinished(scanFinished).ScanLateFinding(scanLateFinding).ScanReportPublished(scanReportPublished).ScanSchedulePaused(scanSchedulePaused).ScannerOutdated(scannerOutdated).UploadLinkReceived(uploadLinkReceived).VersionDecided(versionDecided).WeeklySummary(weeklySummary).Execute()

Switch the user's push messages per kind

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/gobugfree/cli/v3/api"
)

func main() {
	availabilityCertificateExpiring := "availabilityCertificateExpiring_example" // string | Organization members: send \\\"on\\\" for email before a certificate ends that one of your availability checks sees, omit to switch it off (optional)
	availabilityDomainExpiring := "availabilityDomainExpiring_example" // string | Organization members: send \\\"on\\\" for email before the registration of a domain ends that one of your availability checks watches, omit to switch it off (optional)
	availabilityDown := "availabilityDown_example" // string | Organization members: send \\\"on\\\" for email when an availability check of your organization fails, omit to switch it off (optional)
	availabilityRecovered := "availabilityRecovered_example" // string | Organization members: send \\\"on\\\" for email when an availability check answers again after an incident, omit to switch it off (optional)
	deliverableReleased := "deliverableReleased_example" // string | Organization members: send \\\"on\\\" for email on released engagement deliverables, omit to switch it off (optional)
	engagementRulesChanged := "engagementRulesChanged_example" // string | Send \\\"on\\\" for email on program rule changes, omit to switch it off (optional)
	engagementStatusChanged := "engagementStatusChanged_example" // string | Send \\\"on\\\" for email on program status changes, omit to switch it off (optional)
	exposureLookalikeRegistered := "exposureLookalikeRegistered_example" // string | Organization members: send \\\"on\\\" for email when a domain that is easily taken for one of yours is registered, omit to switch it off (optional)
	exposureSubdomainsFound := "exposureSubdomainsFound_example" // string | Organization members: send \\\"on\\\" for email when a subdomain that was not listed before is found, omit to switch it off (optional)
	exposureSurfaceGrew := "exposureSurfaceGrew_example" // string | Organization members: send \\\"on\\\" for email when a new open port or a subdomain that can be taken over is found, omit to switch it off (optional)
	findingsDueSoon := "findingsDueSoon_example" // string | Organization members: send \\\"on\\\" for email when open findings are due in the next days, omit to switch it off (optional)
	findingsExploited := "findingsExploited_example" // string | Organization members: send \\\"on\\\" for email when the vulnerability behind an open finding is known to be exploited, omit to switch it off (optional)
	findingsOverdue := "findingsOverdue_example" // string | Organization members: send \\\"on\\\" for email when the deadline of open findings has passed, omit to switch it off (optional)
	githubStopped := "githubStopped_example" // string | Organization administrators: send \\\"on\\\" for email when a connected GitHub repository takes no issues any more, omit to switch it off (optional)
	locationOffline := "locationOffline_example" // string | Organization members: send \\\"on\\\" for email when one of your organization's own locations no longer answers, omit to switch it off (optional)
	locationOnline := "locationOnline_example" // string | Organization members: send \\\"on\\\" for email when one of your organization's own locations answers again, omit to switch it off (optional)
	monthlyReportReady := "monthlyReportReady_example" // string | Organization members: send \\\"on\\\" for email when the monthly report is ready, omit to switch it off (optional)
	orgReportAwaitingFeedback := "orgReportAwaitingFeedback_example" // string | Organization members: send \\\"on\\\" for email on reports awaiting your decision, omit to switch it off (optional)
	orgReportCommentAdded := "orgReportCommentAdded_example" // string | Organization members: send \\\"on\\\" for email on messages to you on program reports, omit to switch it off (optional)
	orgReportStatusChanged := "orgReportStatusChanged_example" // string | Organization members: send \\\"on\\\" for email on status changes of program reports, omit to switch it off (optional)
	orgReportSubmitted := "orgReportSubmitted_example" // string | Organization members: send \\\"on\\\" for email on new reports to your programs, omit to switch it off (optional)
	organizationDomainProofFailing := "organizationDomainProofFailing_example" // string | Organization members: send \\\"on\\\" for email when the DNS record that proves one of your domains goes missing, omit to switch it off (optional)
	organizationDomainProofLost := "organizationDomainProofLost_example" // string | Organization members: send \\\"on\\\" for email when the proof of one of your domains has ended, omit to switch it off (optional)
	organizationJoinDecided := "organizationJoinDecided_example" // string | Send \\\"on\\\" for email on decisions on your requests to join an organization, omit to switch it off (optional)
	organizationJoinRequested := "organizationJoinRequested_example" // string | Organization members: send \\\"on\\\" for email on join requests from your verified email domains, omit to switch it off (optional)
	reportCommentAdded := "reportCommentAdded_example" // string | Send \\\"on\\\" for email on new report comments, omit to switch it off (optional)
	reportInfoRequested := "reportInfoRequested_example" // string | Send \\\"on\\\" for email on information requests, omit to switch it off (optional)
	reportStatusChanged := "reportStatusChanged_example" // string | Send \\\"on\\\" for email on report status changes, omit to switch it off (optional)
	scanFinished := "scanFinished_example" // string | Organization members: send \\\"on\\\" for email when a scan of an asset has finished, omit to switch it off (optional)
	scanLateFinding := "scanLateFinding_example" // string | Organization members: send \\\"on\\\" for email when a weakness showed after an extended scan had finished, omit to switch it off (optional)
	scanReportPublished := "scanReportPublished_example" // string | Organization members: send \\\"on\\\" for email on new scan reports, omit to switch it off (optional)
	scanSchedulePaused := "scanSchedulePaused_example" // string | Organization administrators: send \\\"on\\\" for email when the planned scans of an asset are paused, omit to switch it off (optional)
	scannerOutdated := "scannerOutdated_example" // string | Organization members: send \\\"on\\\" for email when one of your organization's own scanners needs an update, omit to switch it off (optional)
	uploadLinkReceived := "uploadLinkReceived_example" // string | Organization members: send \\\"on\\\" for email on files that arrive through your upload links, omit to switch it off (optional)
	versionDecided := "versionDecided_example" // string | Send \\\"on\\\" for email on content review decisions (a program, the organization profile, an asset), omit to switch it off (optional)
	weeklySummary := "weeklySummary_example" // string | Organization members: send \\\"on\\\" for the weekly security summary by email, omit to switch it off (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationsAPI.PostNotificationsPushPreferences(context.Background()).AvailabilityCertificateExpiring(availabilityCertificateExpiring).AvailabilityDomainExpiring(availabilityDomainExpiring).AvailabilityDown(availabilityDown).AvailabilityRecovered(availabilityRecovered).DeliverableReleased(deliverableReleased).EngagementRulesChanged(engagementRulesChanged).EngagementStatusChanged(engagementStatusChanged).ExposureLookalikeRegistered(exposureLookalikeRegistered).ExposureSubdomainsFound(exposureSubdomainsFound).ExposureSurfaceGrew(exposureSurfaceGrew).FindingsDueSoon(findingsDueSoon).FindingsExploited(findingsExploited).FindingsOverdue(findingsOverdue).GithubStopped(githubStopped).LocationOffline(locationOffline).LocationOnline(locationOnline).MonthlyReportReady(monthlyReportReady).OrgReportAwaitingFeedback(orgReportAwaitingFeedback).OrgReportCommentAdded(orgReportCommentAdded).OrgReportStatusChanged(orgReportStatusChanged).OrgReportSubmitted(orgReportSubmitted).OrganizationDomainProofFailing(organizationDomainProofFailing).OrganizationDomainProofLost(organizationDomainProofLost).OrganizationJoinDecided(organizationJoinDecided).OrganizationJoinRequested(organizationJoinRequested).ReportCommentAdded(reportCommentAdded).ReportInfoRequested(reportInfoRequested).ReportStatusChanged(reportStatusChanged).ScanFinished(scanFinished).ScanLateFinding(scanLateFinding).ScanReportPublished(scanReportPublished).ScanSchedulePaused(scanSchedulePaused).ScannerOutdated(scannerOutdated).UploadLinkReceived(uploadLinkReceived).VersionDecided(versionDecided).WeeklySummary(weeklySummary).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.PostNotificationsPushPreferences``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PostNotificationsPushPreferences`: MessagePushPreferenceList
	fmt.Fprintf(os.Stdout, "Response from `NotificationsAPI.PostNotificationsPushPreferences`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPostNotificationsPushPreferencesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **availabilityCertificateExpiring** | **string** | Organization members: send \\\&quot;on\\\&quot; for email before a certificate ends that one of your availability checks sees, omit to switch it off | 
 **availabilityDomainExpiring** | **string** | Organization members: send \\\&quot;on\\\&quot; for email before the registration of a domain ends that one of your availability checks watches, omit to switch it off | 
 **availabilityDown** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when an availability check of your organization fails, omit to switch it off | 
 **availabilityRecovered** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when an availability check answers again after an incident, omit to switch it off | 
 **deliverableReleased** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on released engagement deliverables, omit to switch it off | 
 **engagementRulesChanged** | **string** | Send \\\&quot;on\\\&quot; for email on program rule changes, omit to switch it off | 
 **engagementStatusChanged** | **string** | Send \\\&quot;on\\\&quot; for email on program status changes, omit to switch it off | 
 **exposureLookalikeRegistered** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when a domain that is easily taken for one of yours is registered, omit to switch it off | 
 **exposureSubdomainsFound** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when a subdomain that was not listed before is found, omit to switch it off | 
 **exposureSurfaceGrew** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when a new open port or a subdomain that can be taken over is found, omit to switch it off | 
 **findingsDueSoon** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when open findings are due in the next days, omit to switch it off | 
 **findingsExploited** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when the vulnerability behind an open finding is known to be exploited, omit to switch it off | 
 **findingsOverdue** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when the deadline of open findings has passed, omit to switch it off | 
 **githubStopped** | **string** | Organization administrators: send \\\&quot;on\\\&quot; for email when a connected GitHub repository takes no issues any more, omit to switch it off | 
 **locationOffline** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when one of your organization&#39;s own locations no longer answers, omit to switch it off | 
 **locationOnline** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when one of your organization&#39;s own locations answers again, omit to switch it off | 
 **monthlyReportReady** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when the monthly report is ready, omit to switch it off | 
 **orgReportAwaitingFeedback** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on reports awaiting your decision, omit to switch it off | 
 **orgReportCommentAdded** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on messages to you on program reports, omit to switch it off | 
 **orgReportStatusChanged** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on status changes of program reports, omit to switch it off | 
 **orgReportSubmitted** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on new reports to your programs, omit to switch it off | 
 **organizationDomainProofFailing** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when the DNS record that proves one of your domains goes missing, omit to switch it off | 
 **organizationDomainProofLost** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when the proof of one of your domains has ended, omit to switch it off | 
 **organizationJoinDecided** | **string** | Send \\\&quot;on\\\&quot; for email on decisions on your requests to join an organization, omit to switch it off | 
 **organizationJoinRequested** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on join requests from your verified email domains, omit to switch it off | 
 **reportCommentAdded** | **string** | Send \\\&quot;on\\\&quot; for email on new report comments, omit to switch it off | 
 **reportInfoRequested** | **string** | Send \\\&quot;on\\\&quot; for email on information requests, omit to switch it off | 
 **reportStatusChanged** | **string** | Send \\\&quot;on\\\&quot; for email on report status changes, omit to switch it off | 
 **scanFinished** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when a scan of an asset has finished, omit to switch it off | 
 **scanLateFinding** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when a weakness showed after an extended scan had finished, omit to switch it off | 
 **scanReportPublished** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on new scan reports, omit to switch it off | 
 **scanSchedulePaused** | **string** | Organization administrators: send \\\&quot;on\\\&quot; for email when the planned scans of an asset are paused, omit to switch it off | 
 **scannerOutdated** | **string** | Organization members: send \\\&quot;on\\\&quot; for email when one of your organization&#39;s own scanners needs an update, omit to switch it off | 
 **uploadLinkReceived** | **string** | Organization members: send \\\&quot;on\\\&quot; for email on files that arrive through your upload links, omit to switch it off | 
 **versionDecided** | **string** | Send \\\&quot;on\\\&quot; for email on content review decisions (a program, the organization profile, an asset), omit to switch it off | 
 **weeklySummary** | **string** | Organization members: send \\\&quot;on\\\&quot; for the weekly security summary by email, omit to switch it off | 

### Return type

[**MessagePushPreferenceList**](MessagePushPreferenceList.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostNotificationsPushRenew

> PostNotificationsPushRenew(ctx).Auth(auth).Endpoint(endpoint).P256dh(p256dh).Replaces(replaces).VapidKey(vapidKey).Execute()

Keep a push device whose browser got a new subscription



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/gobugfree/cli/v3/api"
)

func main() {
	auth := "auth_example" // string | 
	endpoint := "endpoint_example" // string | 
	p256dh := "p256dh_example" // string | 
	replaces := []string{"Inner_example"} // []string | 
	vapidKey := "vapidKey_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.PostNotificationsPushRenew(context.Background()).Auth(auth).Endpoint(endpoint).P256dh(p256dh).Replaces(replaces).VapidKey(vapidKey).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.PostNotificationsPushRenew``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPostNotificationsPushRenewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **auth** | **string** |  | 
 **endpoint** | **string** |  | 
 **p256dh** | **string** |  | 
 **replaces** | **[]string** |  | 
 **vapidKey** | **string** |  | 

### Return type

 (empty response body)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostNotificationsPushTest

> PostNotificationsPushTest(ctx, subscriptionId).Execute()

Send a test push message to one of the user's devices; refused within a minute of the last

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/gobugfree/cli/v3/api"
)

func main() {
	subscriptionId := "subscriptionId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.PostNotificationsPushTest(context.Background(), subscriptionId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.PostNotificationsPushTest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**subscriptionId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiPostNotificationsPushTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostNotificationsRead

> PostNotificationsRead(ctx, notificationId).Execute()

Mark one notification of the user as read; 404 for other users' notifications

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/gobugfree/cli/v3/api"
)

func main() {
	notificationId := "notificationId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.PostNotificationsRead(context.Background(), notificationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.PostNotificationsRead``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**notificationId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiPostNotificationsReadRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostNotificationsReadAll

> PostNotificationsReadAll(ctx).Execute()

Mark every notification of the user as read

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/gobugfree/cli/v3/api"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.NotificationsAPI.PostNotificationsReadAll(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationsAPI.PostNotificationsReadAll``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiPostNotificationsReadAllRequest struct via the builder pattern


### Return type

 (empty response body)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

