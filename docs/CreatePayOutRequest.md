# CreatePayOutRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PaymethodId** | **int32** | ID метода вывода  | [default to null]
**ExternalId** | **string** | Внешний ID | [optional] [default to null]
**UserId** | **string** | Ваш IDклиента | [default to null]
**Rate** | **string** | Курс конвертации (Если указан, производится проверка) | [optional] [default to null]
**ReceiveAmount** | **string** | Сумма к зачислению | [default to null]
**WithdrawalDetails** | [***CreatePayOutWithdrawalDetails**](CreatePayOutWithdrawalDetails.md) |  | [default to null]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

