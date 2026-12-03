# \UploadAPI

All URIs are relative to *https://app.gobugfree.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetUploadByToken**](UploadAPI.md#GetUploadByToken) | **Get** /upload/{token} | The page behind an upload link: the organization the files go to, the link&#39;s label, and until when it takes files; public: the token is the credential
[**PostUploadByToken**](UploadAPI.md#PostUploadByToken) | **Post** /upload/{token} | Upload one file through an upload link (multipart: the file as &#39;file&#39; and an optional &#39;summary&#39;); public: the token is the credential. 429 with Retry-After while the server takes another large upload



## GetUploadByToken

> DocumentPublicUploadLink GetUploadByToken(ctx, token).Execute()

The page behind an upload link: the organization the files go to, the link's label, and until when it takes files; public: the token is the credential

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
	token := "token_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UploadAPI.GetUploadByToken(context.Background(), token).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UploadAPI.GetUploadByToken``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetUploadByToken`: DocumentPublicUploadLink
	fmt.Fprintf(os.Stdout, "Response from `UploadAPI.GetUploadByToken`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**token** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUploadByTokenRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DocumentPublicUploadLink**](DocumentPublicUploadLink.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostUploadByToken

> DocumentReceived PostUploadByToken(ctx, token).File(file).Execute()

Upload one file through an upload link (multipart: the file as 'file' and an optional 'summary'); public: the token is the credential. 429 with Retry-After while the server takes another large upload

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
	token := "token_example" // string | 
	file := os.NewFile(1234, "some_file") // *os.File | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UploadAPI.PostUploadByToken(context.Background(), token).File(file).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UploadAPI.PostUploadByToken``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PostUploadByToken`: DocumentReceived
	fmt.Fprintf(os.Stdout, "Response from `UploadAPI.PostUploadByToken`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**token** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiPostUploadByTokenRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **file** | ***os.File** |  | 

### Return type

[**DocumentReceived**](DocumentReceived.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

