# {{classname}}

All URIs are relative to */*

Method | HTTP request | Description
------------- | ------------- | -------------
[**V4PartnersPayinCreate**](PayInApi.md#V4PartnersPayinCreate) | **Post** /api/v4/partners/payin/ | Создать PayIn
[**V4PartnersPayinRetrieve**](PayInApi.md#V4PartnersPayinRetrieve) | **Get** /api/v4/partners/payin/{payin_id}/ | Детали PayIn

# **V4PartnersPayinCreate**
> CreatePayInResponse V4PartnersPayinCreate(ctx, body, userId, paymethodId, rate, payAmount, purpose, userId, paymethodId, rate, payAmount, purpose)
Создать PayIn

Создаёт заявку на пополнение (фиат → крипто) для суб-аккаунта партнёра.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **body** | [**CreatePayInRequest**](CreatePayInRequest.md)|  | 
  **userId** | **string**|  | 
  **paymethodId** | **int32**|  | 
  **rate** | **string**|  | 
  **payAmount** | **string**|  | 
  **purpose** | **string**|  | 
  **userId** | **string**|  | 
  **paymethodId** | **int32**|  | 
  **rate** | **string**|  | 
  **payAmount** | **string**|  | 
  **purpose** | **string**|  | 

### Return type

[**CreatePayInResponse**](CreatePayInResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: application/json, application/x-www-form-urlencoded, multipart/form-data
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **V4PartnersPayinRetrieve**
> DetailPayInResponse V4PartnersPayinRetrieve(ctx, payinId)
Детали PayIn

Возвращает детальную информацию о конкретном PayIn (как _serialize_payin с full=True).

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **payinId** | **int32**|  | 

### Return type

[**DetailPayInResponse**](DetailPayInResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

