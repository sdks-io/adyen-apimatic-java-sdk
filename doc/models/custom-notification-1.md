
# Custom Notification 1

Custom test notification object. Required when the [`types`](https://docs.adyen.com/api-explorer/#/ManagementService/v1/post/companies/{companyId}/webhooks/{webhookId}/test__reqParam_types) list contains **CUSTOM**.

## Structure

`CustomNotification1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | [`Amount`](../../doc/models/amount.md) | Optional | The amount of the payment that the notification is about. Set the value in [minor units](https://docs.adyen.com/development-resources/currency-codes). | Amount getAmount() | setAmount(Amount amount) |
| `EventCode` | `String` | Optional | The event that caused the notification to be sent.Currently supported values:<br><br>* **AUTHORISATION**<br>* **CANCELLATION**<br>* **REFUND**<br>* **CAPTURE**<br>* **REPORT_AVAILABLE**<br>* **CHARGEBACK**<br>* **REQUEST_FOR_INFORMATION**<br>* **NOTIFICATION_OF_CHARGEBACK**<br>* **NOTIFICATIONTEST**<br>* **ORDER_OPENED**<br>* **ORDER_CLOSED**<br>* **CHARGEBACK_REVERSED**<br>* **REFUNDED_REVERSED**<br>* **REFUND_WITH_DATA** | String getEventCode() | setEventCode(String eventCode) |
| `EventDate` | `LocalDateTime` | Optional | The time of the event. Format: [ISO 8601](http://www.w3.org/TR/NOTE-datetime), YYYY-MM-DDThh:mm:ssTZD. | LocalDateTime getEventDate() | setEventDate(LocalDateTime eventDate) |
| `MerchantReference` | `String` | Optional | Your reference for the custom test notification. | String getMerchantReference() | setMerchantReference(String merchantReference) |
| `PaymentMethod` | `String` | Optional | The payment method for the payment that the notification is about. Possible values:<br><br>* **amex**<br>* **visa**<br>* **mc**<br>* **maestro**<br>* **bcmc**<br>* **paypal**<br>* **sms**<br>* **bankTransfer_NL**<br>* **bankTransfer_DE**<br>* **bankTransfer_BE**<br>* **ideal**<br>* **elv**<br>* **sepadirectdebit** | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `Reason` | `String` | Optional | A description of what caused the notification. | String getReason() | setReason(String reason) |
| `Success` | `Boolean` | Optional | The outcome of the event which the notification is about. Set to either **true** or **false**. | Boolean getSuccess() | setSuccess(Boolean success) |

## Example (as JSON)

```json
{
  "amount": {
    "currency": "currency2",
    "value": 110
  },
  "eventCode": "eventCode2",
  "eventDate": "2016-03-13T12:52:32.123Z",
  "merchantReference": "merchantReference4",
  "paymentMethod": "paymentMethod0"
}
```

