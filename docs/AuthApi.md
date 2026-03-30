# {{classname}}

All URIs are relative to */*

Method | HTTP request | Description
------------- | ------------- | -------------
[**V4SessionJwtCreate**](AuthApi.md#V4SessionJwtCreate) | **Post** /api/v4/session/jwt/ | Получить JWT токен

# **V4SessionJwtCreate**
> GenerateJwtResponse V4SessionJwtCreate(ctx, body, kid, jwtToken, kid, jwtToken)
Получить JWT токен

Обменивает подписанный партнёром JWT (RS256) на сессионный JWT платформы.  `kid` — UUID API-ключа партнёра, `jwt_token` — токен подписанный приватным ключом партнёра.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **body** | [**GenerateJwtRequest**](GenerateJwtRequest.md)|  | 
  **kid** | **string**|  | 
  **jwtToken** | **string**|  | 
  **kid** | **string**|  | 
  **jwtToken** | **string**|  | 

### Return type

[**GenerateJwtResponse**](GenerateJWTResponse.md)

### Authorization

[jwtAuth](../README.md#jwtAuth)

### HTTP request headers

 - **Content-Type**: application/json, application/x-www-form-urlencoded, multipart/form-data
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

