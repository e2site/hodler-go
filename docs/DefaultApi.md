# {{classname}}

All URIs are relative to */*

Method | HTTP request | Description
------------- | ------------- | -------------
[**V4PartnersBalanceRetrieve**](DefaultApi.md#V4PartnersBalanceRetrieve) | **Get** /api/v4/partners/balance/ | Баланс партнёра
[**V4PartnersPaymethodsRetrieve**](DefaultApi.md#V4PartnersPaymethodsRetrieve) | **Get** /api/v4/partners/paymethods/ | Список методов оплаты
[**V4PartnersRateRetrieve**](DefaultApi.md#V4PartnersRateRetrieve) | **Get** /api/v4/partners/rate/ | Курс конвертации

# **V4PartnersBalanceRetrieve**
> BalanceResponse V4PartnersBalanceRetrieve(ctx, )
Баланс партнёра

Возвращает балансы всех счетов партнёра по каждой валюте.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**BalanceResponse**](BalanceResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **V4PartnersPaymethodsRetrieve**
> PaymethodListResponse V4PartnersPaymethodsRetrieve(ctx, optional)
Список методов оплаты

Возвращает список активных методов оплаты и вывода. Без авторизации

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***DefaultApiV4PartnersPaymethodsRetrieveOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a DefaultApiV4PartnersPaymethodsRetrieveOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **currency** | **optional.String**| Фильтр по коду валюты, например &#x60;RUB&#x60; или &#x60;USDT&#x60; | 
 **method** | **optional.String**| Фильтр по методу: &#x60;card&#x60; | &#x60;crypto&#x60; | &#x60;bank_transfer&#x60; | &#x60;FPS&#x60; | 
 **type_** | **optional.String**| Фильтр по типу: &#x60;deposit&#x60; | &#x60;withdrawal&#x60; | 

### Return type

[**PaymethodListResponse**](PaymethodListResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **V4PartnersRateRetrieve**
> ExchangeRateResponse V4PartnersRateRetrieve(ctx, fromCurrency, toCurrency, optional)
Курс конвертации

Возвращает курс конвертации между двумя валютами

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **fromCurrency** | **string**| Код валюты списания (напр. USDT) | 
  **toCurrency** | **string**| Код валюты зачисления (напр. RUB) | 
 **optional** | ***DefaultApiV4PartnersRateRetrieveOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a DefaultApiV4PartnersRateRetrieveOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **amount** | **optional.String**| Сумма для расчёта (default&#x3D;1) | 

### Return type

[**ExchangeRateResponse**](ExchangeRateResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

