# {{classname}}

All URIs are relative to */*

Method | HTTP request | Description
------------- | ------------- | -------------
[**V4PartnersAccountsSignupCreate**](_Api.md#V4PartnersAccountsSignupCreate) | **Post** /api/v4/partners/accounts/signup/ | Регистрация Клиента
[**V4PartnersAccountsUsersInfoCreate**](_Api.md#V4PartnersAccountsUsersInfoCreate) | **Post** /api/v4/partners/accounts/users/info/ | Информация о Клиенте

# **V4PartnersAccountsSignupCreate**
> RegisterV4Response V4PartnersAccountsSignupCreate(ctx, body, email, userId, phone, userType, email, userId, phone, userType)
Регистрация Клиента

Создаёт клиента.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **body** | [**RegisterV4Request**](RegisterV4Request.md)|  | 
  **email** | **string**|  | 
  **userId** | **string**|  | 
  **phone** | **string**|  | 
  **userType** | [**RegisterV4RequestUserTypeEnum**](.md)|  | 
  **email** | **string**|  | 
  **userId** | **string**|  | 
  **phone** | **string**|  | 
  **userType** | [**RegisterV4RequestUserTypeEnum**](.md)|  | 

### Return type

[**RegisterV4Response**](RegisterV4Response.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: application/json, application/x-www-form-urlencoded, multipart/form-data
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **V4PartnersAccountsUsersInfoCreate**
> UserInfoResponse V4PartnersAccountsUsersInfoCreate(ctx, body, userId, userId)
Информация о Клиенте

Возвращает данные клиента партнёра по Вашему ID, включая KYC.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **body** | [**UserInfoRequest**](UserInfoRequest.md)|  | 
  **userId** | **string**|  | 
  **userId** | **string**|  | 

### Return type

[**UserInfoResponse**](UserInfoResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: application/json, application/x-www-form-urlencoded, multipart/form-data
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

