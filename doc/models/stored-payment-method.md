
# Stored Payment Method

## Structure

`StoredPaymentMethod`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Cashtag` | `String` | Optional | Cash App issued cashtag for recurring payment | String getCashtag() | setCashtag(String cashtag) |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `CustomerId` | `String` | Optional | Cash App issued customerId for recurring payment | String getCustomerId() | setCustomerId(String customerId) |
| `GrantId` | `String` | Optional | Cash App issued grantId for one time payment | String getGrantId() | setGrantId(String grantId) |
| `OnFileGrantId` | `String` | Optional | Cash App issued onFileGrantId for recurring payment | String getOnFileGrantId() | setOnFileGrantId(String onFileGrantId) |
| `RecurringDetailReference` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token. | String getRecurringDetailReference() | setRecurringDetailReference(String recurringDetailReference) |
| `RequestId` | `String` | Optional | Cash App request id | String getRequestId() | setRequestId(String requestId) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `StoredPaymentMethodId` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token.<br><br>**Constraints**: *Maximum Length*: `64` | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |
| `Subtype` | `String` | Optional | The payment method subtype. | String getSubtype() | setSubtype(String subtype) |
| `Type` | [`Type14`](../../doc/models/type-14.md) | Optional | cashapp<br><br>**Default**: `Type14.CASHAPP` | Type14 getType() | setType(Type14 type) |

## Example (as JSON)

```json
{
  "type": "cashapp",
  "cashtag": "cashtag0",
  "checkoutAttemptId": "checkoutAttemptId8",
  "customerId": "customerId6",
  "grantId": "grantId0",
  "onFileGrantId": "onFileGrantId0"
}
```

