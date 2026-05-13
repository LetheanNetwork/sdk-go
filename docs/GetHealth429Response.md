# GetHealth429Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Error** | Pointer to [**Error**](Error.md) |  | [optional] 
**Meta** | Pointer to [**Meta**](Meta.md) |  | [optional] 
**Success** | **bool** |  | 

## Methods

### NewGetHealth429Response

`func NewGetHealth429Response(success bool, ) *GetHealth429Response`

NewGetHealth429Response instantiates a new GetHealth429Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetHealth429ResponseWithDefaults

`func NewGetHealth429ResponseWithDefaults() *GetHealth429Response`

NewGetHealth429ResponseWithDefaults instantiates a new GetHealth429Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetError

`func (o *GetHealth429Response) GetError() Error`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *GetHealth429Response) GetErrorOk() (*Error, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *GetHealth429Response) SetError(v Error)`

SetError sets Error field to given value.

### HasError

`func (o *GetHealth429Response) HasError() bool`

HasError returns a boolean if a field has been set.

### GetMeta

`func (o *GetHealth429Response) GetMeta() Meta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *GetHealth429Response) GetMetaOk() (*Meta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *GetHealth429Response) SetMeta(v Meta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *GetHealth429Response) HasMeta() bool`

HasMeta returns a boolean if a field has been set.

### GetSuccess

`func (o *GetHealth429Response) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *GetHealth429Response) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *GetHealth429Response) SetSuccess(v bool)`

SetSuccess sets Success field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


