# CartProxyCall

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HttpMethod** | **string** | HTTP method of the request to the platform. | 
**Path** | **string** | Path of the resource, relative to the root of the API of the platform. The store address and the credentials of the connection are added by API2Cart. | 
**Query** | Pointer to [**[]CartProxyCallQueryInner**](CartProxyCallQueryInner.md) | Query string parameters of the request to the platform, in the order they are sent. API2Cart encodes the names and the values; the query string they make may be up to 8000 bytes. | [optional] 
**Body** | Pointer to **string** | Body of the request to the platform, as a string. | [optional] 
**PlatformApiVersion** | Pointer to **string** | Version of the API of the platform the request is sent to. By default, the version the integration works with. | [optional] 
**IdempotencyKey** | Pointer to **string** | A unique identifier associated with a specific request. Repeated requests with the same &lt;strong&gt;idempotency_key&lt;/strong&gt; return a cached response without re-executing the business logic. &lt;strong&gt;Please note that the cache lifetime is 15 minutes.&lt;/strong&gt; | [optional] 

## Methods

### NewCartProxyCall

`func NewCartProxyCall(httpMethod string, path string, ) *CartProxyCall`

NewCartProxyCall instantiates a new CartProxyCall object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCartProxyCallWithDefaults

`func NewCartProxyCallWithDefaults() *CartProxyCall`

NewCartProxyCallWithDefaults instantiates a new CartProxyCall object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHttpMethod

`func (o *CartProxyCall) GetHttpMethod() string`

GetHttpMethod returns the HttpMethod field if non-nil, zero value otherwise.

### GetHttpMethodOk

`func (o *CartProxyCall) GetHttpMethodOk() (*string, bool)`

GetHttpMethodOk returns a tuple with the HttpMethod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHttpMethod

`func (o *CartProxyCall) SetHttpMethod(v string)`

SetHttpMethod sets HttpMethod field to given value.


### GetPath

`func (o *CartProxyCall) GetPath() string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *CartProxyCall) GetPathOk() (*string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *CartProxyCall) SetPath(v string)`

SetPath sets Path field to given value.


### GetQuery

`func (o *CartProxyCall) GetQuery() []CartProxyCallQueryInner`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *CartProxyCall) GetQueryOk() (*[]CartProxyCallQueryInner, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *CartProxyCall) SetQuery(v []CartProxyCallQueryInner)`

SetQuery sets Query field to given value.

### HasQuery

`func (o *CartProxyCall) HasQuery() bool`

HasQuery returns a boolean if a field has been set.

### GetBody

`func (o *CartProxyCall) GetBody() string`

GetBody returns the Body field if non-nil, zero value otherwise.

### GetBodyOk

`func (o *CartProxyCall) GetBodyOk() (*string, bool)`

GetBodyOk returns a tuple with the Body field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBody

`func (o *CartProxyCall) SetBody(v string)`

SetBody sets Body field to given value.

### HasBody

`func (o *CartProxyCall) HasBody() bool`

HasBody returns a boolean if a field has been set.

### GetPlatformApiVersion

`func (o *CartProxyCall) GetPlatformApiVersion() string`

GetPlatformApiVersion returns the PlatformApiVersion field if non-nil, zero value otherwise.

### GetPlatformApiVersionOk

`func (o *CartProxyCall) GetPlatformApiVersionOk() (*string, bool)`

GetPlatformApiVersionOk returns a tuple with the PlatformApiVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformApiVersion

`func (o *CartProxyCall) SetPlatformApiVersion(v string)`

SetPlatformApiVersion sets PlatformApiVersion field to given value.

### HasPlatformApiVersion

`func (o *CartProxyCall) HasPlatformApiVersion() bool`

HasPlatformApiVersion returns a boolean if a field has been set.

### GetIdempotencyKey

`func (o *CartProxyCall) GetIdempotencyKey() string`

GetIdempotencyKey returns the IdempotencyKey field if non-nil, zero value otherwise.

### GetIdempotencyKeyOk

`func (o *CartProxyCall) GetIdempotencyKeyOk() (*string, bool)`

GetIdempotencyKeyOk returns a tuple with the IdempotencyKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdempotencyKey

`func (o *CartProxyCall) SetIdempotencyKey(v string)`

SetIdempotencyKey sets IdempotencyKey field to given value.

### HasIdempotencyKey

`func (o *CartProxyCall) HasIdempotencyKey() bool`

HasIdempotencyKey returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


