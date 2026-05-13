# GetHealth200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Data** | Pointer to **string** |  | [optional] 
**Error** | Pointer to [**Error**](Error.md) |  | [optional] 
**Meta** | Pointer to [**Meta**](Meta.md) |  | [optional] 
**Success** | **bool** |  | 

## Methods

### NewGetHealth200Response

`func NewGetHealth200Response(success bool, ) *GetHealth200Response`

NewGetHealth200Response instantiates a new GetHealth200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetHealth200ResponseWithDefaults

`func NewGetHealth200ResponseWithDefaults() *GetHealth200Response`

NewGetHealth200ResponseWithDefaults instantiates a new GetHealth200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetData

`func (o *GetHealth200Response) GetData() string`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *GetHealth200Response) GetDataOk() (*string, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *GetHealth200Response) SetData(v string)`

SetData sets Data field to given value.

### HasData

`func (o *GetHealth200Response) HasData() bool`

HasData returns a boolean if a field has been set.

### GetError

`func (o *GetHealth200Response) GetError() Error`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *GetHealth200Response) GetErrorOk() (*Error, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *GetHealth200Response) SetError(v Error)`

SetError sets Error field to given value.

### HasError

`func (o *GetHealth200Response) HasError() bool`

HasError returns a boolean if a field has been set.

### GetMeta

`func (o *GetHealth200Response) GetMeta() Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *GetHealth200Response) GetMetaOk() (*Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *GetHealth200Response) SetMeta(v Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *GetHealth200Response) HasMeta() bool`

HasMeta returns a boolean if a field has been set.

### GetSuccess

`func (o *GetHealth200Response) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *GetHealth200Response) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *GetHealth200Response) SetSuccess(v bool)`

SetSuccess sets Success field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


