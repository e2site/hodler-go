# {{classname}}

All URIs are relative to */*

Method | HTTP request | Description
------------- | ------------- | -------------
[**V4PartnersBalanceRetrieve**](DefaultApi.md#V4PartnersBalanceRetrieve) | **Get** /api/v4/partners/balance/ | Баланс партнёра
[**V4PartnersConversionsCalculateCreate**](DefaultApi.md#V4PartnersConversionsCalculateCreate) | **Post** /api/v4/partners/conversions/calculate/ | Расчёт конвертации (партнёр)
[**V4PartnersConversionsCreateCreate**](DefaultApi.md#V4PartnersConversionsCreateCreate) | **Post** /api/v4/partners/conversions/create/ | Создать конвертацию (партнёр)
[**V4PartnersDepositGenerateAddressCreate**](DefaultApi.md#V4PartnersDepositGenerateAddressCreate) | **Post** /api/v4/partners/deposit/generate-address/ | Сгенерировать адрес для пополнения (партнёр)
[**V4PartnersDepositsRetrieve**](DefaultApi.md#V4PartnersDepositsRetrieve) | **Get** /api/v4/partners/deposits/ | Список депозитов (партнёр)
[**V4PartnersDepositsRetrieve2**](DefaultApi.md#V4PartnersDepositsRetrieve2) | **Get** /api/v4/partners/deposits/{deposit_id}/ | Детали депозита (партнёр)
[**V4PartnersPaymethodsRetrieve**](DefaultApi.md#V4PartnersPaymethodsRetrieve) | **Get** /api/v4/partners/paymethods/ | Список методов оплаты
[**V4PartnersRateRetrieve**](DefaultApi.md#V4PartnersRateRetrieve) | **Get** /api/v4/partners/rate/ | Курс конвертации
[**V4PartnersWithdrawalCreateCreate**](DefaultApi.md#V4PartnersWithdrawalCreateCreate) | **Post** /api/v4/partners/withdrawal/create/ | Создать заявку на вывод (партнёр)
[**V4PartnersWithdrawalsRetrieve**](DefaultApi.md#V4PartnersWithdrawalsRetrieve) | **Get** /api/v4/partners/withdrawals/ | Список выводов (партнёр)
[**V4PartnersWithdrawalsRetrieve2**](DefaultApi.md#V4PartnersWithdrawalsRetrieve2) | **Get** /api/v4/partners/withdrawals/{withdrawal_id}/ | Детали вывода (партнёр)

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

# **V4PartnersConversionsCalculateCreate**
> PartnerConversionCalculateResponse V4PartnersConversionsCalculateCreate(ctx, body, fromCurrency, toCurrency, amount, fromCurrency, toCurrency, amount)
Расчёт конвертации (партнёр)

Рассчитывает курс и суммы конвертации для пользователя, привязанного к JWT сессии. Требуется заголовок `Authorization: JWT <token>`.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **body** | [**PartnerConversionCalculateRequest**](PartnerConversionCalculateRequest.md)|  | 
  **fromCurrency** | **string**|  | 
  **toCurrency** | **string**|  | 
  **amount** | **string**|  | 
  **fromCurrency** | **string**|  | 
  **toCurrency** | **string**|  | 
  **amount** | **string**|  | 

### Return type

[**PartnerConversionCalculateResponse**](PartnerConversionCalculateResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: application/json, application/x-www-form-urlencoded, multipart/form-data
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **V4PartnersConversionsCreateCreate**
> PartnerConversionCreateResponse V4PartnersConversionsCreateCreate(ctx, body, fromCurrency, toCurrency, amount, fromToken, toToken, acceptRateDeviation, expectedRate, fromCurrency, toCurrency, amount, fromToken, toToken, acceptRateDeviation, expectedRate)
Создать конвертацию (партнёр)

Выполняет конвертацию через АБС для пользователя JWT-сессии. При расхождении курса с ожидаемым вернётся 409, если не передан `accept_rate_deviation: true`.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **body** | [**PartnerConversionCreateRequest**](PartnerConversionCreateRequest.md)|  | 
  **fromCurrency** | **string**|  | 
  **toCurrency** | **string**|  | 
  **amount** | **string**|  | 
  **fromToken** | **string**|  | 
  **toToken** | **string**|  | 
  **acceptRateDeviation** | **bool**|  | 
  **expectedRate** | **string**|  | 
  **fromCurrency** | **string**|  | 
  **toCurrency** | **string**|  | 
  **amount** | **string**|  | 
  **fromToken** | **string**|  | 
  **toToken** | **string**|  | 
  **acceptRateDeviation** | **bool**|  | 
  **expectedRate** | **string**|  | 

### Return type

[**PartnerConversionCreateResponse**](PartnerConversionCreateResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: application/json, application/x-www-form-urlencoded, multipart/form-data
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **V4PartnersDepositGenerateAddressCreate**
> PartnerGenerateDepositAddressResponse V4PartnersDepositGenerateAddressCreate(ctx, body, accountId, tokenId, accountId, tokenId)
Сгенерировать адрес для пополнения (партнёр)

Возвращает существующий или создаёт новый крипто-адрес для счёта пользователя JWT-сессии. Только некастодиальные крипто-счета и активные токены.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **body** | [**PartnerGenerateDepositAddressRequest**](PartnerGenerateDepositAddressRequest.md)|  | 
  **accountId** | [**string**](.md)|  | 
  **tokenId** | **int32**|  | 
  **accountId** | [**string**](.md)|  | 
  **tokenId** | **int32**|  | 

### Return type

[**PartnerGenerateDepositAddressResponse**](PartnerGenerateDepositAddressResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: application/json, application/x-www-form-urlencoded, multipart/form-data
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **V4PartnersDepositsRetrieve**
> PartnerDepositsListResponse V4PartnersDepositsRetrieve(ctx, optional)
Список депозитов (партнёр)

Пагинированный список депозитов пользователя JWT-сессии с фильтрами.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***DefaultApiV4PartnersDepositsRetrieveOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a DefaultApiV4PartnersDepositsRetrieveOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **currency** | **optional.String**| Код валюты, например USDT | 
 **depositAddress** | **optional.String**| Адрес кошелька пополнения | 
 **page** | **optional.Int32**| Номер страницы (по умолчанию 1) | 
 **pageSize** | **optional.Int32**| Размер страницы (1–100, по умолчанию 20) | 
 **status** | [**optional.Interface of []string**](string.md)| Фильтр по статусу (можно передать несколько раз) | 
 **txId** | **optional.String**| Идентификатор транзакции в сети | 
 **type_** | **optional.String**| Тип: crypto | fiat | 

### Return type

[**PartnerDepositsListResponse**](PartnerDepositsListResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **V4PartnersDepositsRetrieve2**
> PartnerDepositDetailResponse V4PartnersDepositsRetrieve2(ctx, depositId)
Детали депозита (партнёр)

Полная информация по одному депозиту пользователя JWT-сессии.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **depositId** | **string**|  | 

### Return type

[**PartnerDepositDetailResponse**](PartnerDepositDetailResponse.md)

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

# **V4PartnersWithdrawalCreateCreate**
> PartnerWithdrawalCreateResponse V4PartnersWithdrawalCreateCreate(ctx, body, accountId, methodId, amount, details, accountId, methodId, amount, details)
Создать заявку на вывод (партнёр)

Создаёт заявку на вывод для пользователя JWT-сессии. Поля реквизитов в `details` задаются конфигурацией выбранного Paymethod (обязательные — из настроек метода).

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **body** | [**PartnerWithdrawalCreateRequest**](PartnerWithdrawalCreateRequest.md)|  | 
  **accountId** | [**string**](.md)|  | 
  **methodId** | **int32**|  | 
  **amount** | **string**|  | 
  **details** | [**Object**](.md)|  | 
  **accountId** | [**string**](.md)|  | 
  **methodId** | **int32**|  | 
  **amount** | **string**|  | 
  **details** | [**Object**](.md)|  | 

### Return type

[**PartnerWithdrawalCreateResponse**](PartnerWithdrawalCreateResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: application/json, application/x-www-form-urlencoded, multipart/form-data
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **V4PartnersWithdrawalsRetrieve**
> PartnerWithdrawalsListResponse V4PartnersWithdrawalsRetrieve(ctx, optional)
Список выводов (партнёр)

Пагинированный список заявок на вывод пользователя JWT-сессии.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***DefaultApiV4PartnersWithdrawalsRetrieveOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a DefaultApiV4PartnersWithdrawalsRetrieveOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **currency** | **optional.String**| Код валюты | 
 **page** | **optional.Int32**| Номер страницы (по умолчанию 1) | 
 **pageSize** | **optional.Int32**| Размер страницы (1–100, по умолчанию 20) | 
 **status** | [**optional.Interface of []string**](string.md)| Фильтр по статусу (можно передать несколько раз) | 
 **type_** | **optional.String**| Тип: crypto | fiat | 

### Return type

[**PartnerWithdrawalsListResponse**](PartnerWithdrawalsListResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **V4PartnersWithdrawalsRetrieve2**
> PartnerWithdrawalDetailResponse V4PartnersWithdrawalsRetrieve2(ctx, withdrawalId)
Детали вывода (партнёр)

Полная информация по одной заявке на вывод пользователя JWT-сессии.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **withdrawalId** | **string**|  | 

### Return type

[**PartnerWithdrawalDetailResponse**](PartnerWithdrawalDetailResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

