# PostV1RunnerChat200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Data** | Pointer to [**PostV1RunnerChat200ResponseData**](PostV1RunnerChat200ResponseData.md) |  | [optional] 
**Error** | Pointer to [**Error**](Error.md) |  | [optional] 
**Meta** | Pointer to [**Meta**](Meta.md) |  | [optional] 
**Success** | **bool** |  | 

## Methods

### NewPostV1RunnerChat200Response

`func NewPostV1RunnerChat200Response(success bool, ) *PostV1RunnerChat200Response`

NewPostV1RunnerChat200Response instantiates a new PostV1RunnerChat200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPostV1RunnerChat200ResponseWithDefaults

`func NewPostV1RunnerChat200ResponseWithDefaults() *PostV1RunnerChat200Response`

NewPostV1RunnerChat200ResponseWithDefaults instantiates a new PostV1RunnerChat200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetData

`func (o *PostV1RunnerChat200Response) GetData() PostV1RunnerChat200ResponseData`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *PostV1RunnerChat200Response) GetDataOk() (*PostV1RunnerChat200ResponseData, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *PostV1RunnerChat200Response) SetData(v PostV1RunnerChat200ResponseData)`

SetData sets Data field to given value.

### HasData

`func (o *PostV1RunnerChat200Response) HasData() bool`

HasData returns a boolean if a field has been set.

### GetError

`func (o *PostV1RunnerChat200Response) GetError() Error`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *PostV1RunnerChat200Response) GetErrorOk() (*Error, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *PostV1RunnerChat200Response) SetError(v Error)`

SetError sets Error field to given value.

### HasError

`func (o *PostV1RunnerChat200Response) HasError() bool`

HasError returns a boolean if a field has been set.

### GetMeta

`func (o *PostV1RunnerChat200Response) GetMeta() Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *PostV1RunnerChat200Response) GetMetaOk() (*Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *PostV1RunnerChat200Response) SetMeta(v Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *PostV1RunnerChat200Response) HasMeta() bool`

HasMeta returns a boolean if a field has been set.

### GetSuccess

`func (o *PostV1RunnerChat200Response) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *PostV1RunnerChat200Response) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *PostV1RunnerChat200Response) SetSuccess(v bool)`

SetSuccess sets Success field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


