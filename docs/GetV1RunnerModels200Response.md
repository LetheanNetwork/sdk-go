# GetV1RunnerModels200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Data** | Pointer to [**GetV1RunnerModels200ResponseData**](GetV1RunnerModels200ResponseData.md) |  | [optional] 
**Error** | Pointer to [**Error**](Error.md) |  | [optional] 
**Meta** | Pointer to [**Meta**](Meta.md) |  | [optional] 
**Success** | **bool** |  | 

## Methods

### NewGetV1RunnerModels200Response

`func NewGetV1RunnerModels200Response(success bool, ) *GetV1RunnerModels200Response`

NewGetV1RunnerModels200Response instantiates a new GetV1RunnerModels200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetV1RunnerModels200ResponseWithDefaults

`func NewGetV1RunnerModels200ResponseWithDefaults() *GetV1RunnerModels200Response`

NewGetV1RunnerModels200ResponseWithDefaults instantiates a new GetV1RunnerModels200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetData

`func (o *GetV1RunnerModels200Response) GetData() GetV1RunnerModels200ResponseData`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *GetV1RunnerModels200Response) GetDataOk() (*GetV1RunnerModels200ResponseData, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *GetV1RunnerModels200Response) SetData(v GetV1RunnerModels200ResponseData)`

SetData sets Data field to given value.

### HasData

`func (o *GetV1RunnerModels200Response) HasData() bool`

HasData returns a boolean if a field has been set.

### GetError

`func (o *GetV1RunnerModels200Response) GetError() Error`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *GetV1RunnerModels200Response) GetErrorOk() (*Error, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *GetV1RunnerModels200Response) SetError(v Error)`

SetError sets Error field to given value.

### HasError

`func (o *GetV1RunnerModels200Response) HasError() bool`

HasError returns a boolean if a field has been set.

### GetMeta

`func (o *GetV1RunnerModels200Response) GetMeta() Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *GetV1RunnerModels200Response) GetMetaOk() (*Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *GetV1RunnerModels200Response) SetMeta(v Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *GetV1RunnerModels200Response) HasMeta() bool`

HasMeta returns a boolean if a field has been set.

### GetSuccess

`func (o *GetV1RunnerModels200Response) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *GetV1RunnerModels200Response) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *GetV1RunnerModels200Response) SetSuccess(v bool)`

SetSuccess sets Success field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


