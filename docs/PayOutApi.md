# {{classname}}

All URIs are relative to */*

Method | HTTP request | Description
------------- | ------------- | -------------
[**V4PartnersPayoutCreate**](PayOutApi.md#V4PartnersPayoutCreate) | **Post** /api/v4/partners/payout/ | Создать PayOut
[**V4PartnersPayoutRetrieve**](PayOutApi.md#V4PartnersPayoutRetrieve) | **Get** /api/v4/partners/payout/{payout_id}/ | Детали PayOut

# **V4PartnersPayoutCreate**
> CreatePayOutResponse V4PartnersPayoutCreate(ctx, body, paymethodId, externalId, userId, rate, receiveAmount, withdrawalDetails, paymethodId, externalId, userId, rate, receiveAmount, withdrawalDetails)
Создать PayOut

Создаёт заявку на вывод средств для клиента партнёра.  

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **body** | [**CreatePayOutRequest**](CreatePayOutRequest.md)|  | 
  **paymethodId** | **int32**|  | 
  **externalId** | **string**|  | 
  **userId** | **string**|  | 
  **rate** | **string**|  | 
  **receiveAmount** | **string**|  | 
  **withdrawalDetails** | [**CreatePayOutWithdrawalDetails**](.md)|  | 
  **paymethodId** | **int32**|  | 
  **externalId** | **string**|  | 
  **userId** | **string**|  | 
  **rate** | **string**|  | 
  **receiveAmount** | **string**|  | 
  **withdrawalDetails** | [**CreatePayOutWithdrawalDetails**](.md)|  | 

### Return type

[**CreatePayOutResponse**](CreatePayOutResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: application/json, application/x-www-form-urlencoded, multipart/form-data
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **V4PartnersPayoutRetrieve**
> DetailPayOutResponse V4PartnersPayoutRetrieve(ctx, payoutId)
Детали PayOut

Возвращает детальную информацию о конкретном PayOut (как _serialize_payout с full=True).

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **payoutId** | **int32**|  | 

### Return type

[**DetailPayOutResponse**](DetailPayOutResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

