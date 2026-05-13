# \RunnerAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetV1RunnerModels**](RunnerAPI.md#GetV1RunnerModels) | **Get** /v1/runner/models | List configured runner model routes
[**PostV1RunnerChat**](RunnerAPI.md#PostV1RunnerChat) | **Post** /v1/runner/chat | Multi-turn chat completion
[**PostV1RunnerGenerate**](RunnerAPI.md#PostV1RunnerGenerate) | **Post** /v1/runner/generate | Single-prompt generation



## GetV1RunnerModels

> GetV1RunnerModels200Response GetV1RunnerModels(ctx).Execute()

List configured runner model routes



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.RunnerAPI.GetV1RunnerModels(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RunnerAPI.GetV1RunnerModels``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetV1RunnerModels`: GetV1RunnerModels200Response
	fmt.Fprintf(os.Stdout, "Response from `RunnerAPI.GetV1RunnerModels`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetV1RunnerModelsRequest struct via the builder pattern


### Return type

[**GetV1RunnerModels200Response**](GetV1RunnerModels200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostV1RunnerChat

> PostV1RunnerChat200Response PostV1RunnerChat(ctx).PostV1RunnerChatRequest(postV1RunnerChatRequest).Execute()

Multi-turn chat completion



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	postV1RunnerChatRequest := *openapiclient.NewPostV1RunnerChatRequest([]openapiclient.PostV1RunnerChatRequestMessagesInner{*openapiclient.NewPostV1RunnerChatRequestMessagesInner("Content_example", "Role_example")}) // PostV1RunnerChatRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.RunnerAPI.PostV1RunnerChat(context.Background()).PostV1RunnerChatRequest(postV1RunnerChatRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RunnerAPI.PostV1RunnerChat``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PostV1RunnerChat`: PostV1RunnerChat200Response
	fmt.Fprintf(os.Stdout, "Response from `RunnerAPI.PostV1RunnerChat`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPostV1RunnerChatRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **postV1RunnerChatRequest** | [**PostV1RunnerChatRequest**](PostV1RunnerChatRequest.md) |  | 

### Return type

[**PostV1RunnerChat200Response**](PostV1RunnerChat200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostV1RunnerGenerate

> PostV1RunnerChat200Response PostV1RunnerGenerate(ctx).PostV1RunnerGenerateRequest(postV1RunnerGenerateRequest).Execute()

Single-prompt generation



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	postV1RunnerGenerateRequest := *openapiclient.NewPostV1RunnerGenerateRequest("Prompt_example") // PostV1RunnerGenerateRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.RunnerAPI.PostV1RunnerGenerate(context.Background()).PostV1RunnerGenerateRequest(postV1RunnerGenerateRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `RunnerAPI.PostV1RunnerGenerate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PostV1RunnerGenerate`: PostV1RunnerChat200Response
	fmt.Fprintf(os.Stdout, "Response from `RunnerAPI.PostV1RunnerGenerate`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPostV1RunnerGenerateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **postV1RunnerGenerateRequest** | [**PostV1RunnerGenerateRequest**](PostV1RunnerGenerateRequest.md) |  | 

### Return type

[**PostV1RunnerChat200Response**](PostV1RunnerChat200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

