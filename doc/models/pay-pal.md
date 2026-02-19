
# Pay Pal

## Structure

`PayPal`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `OrderId` | `String` | Optional | The unique ID associated with the order. | String getOrderId() | setOrderId(String orderId) |
| `PayeePreferred` | `String` | Optional | IMMEDIATE_PAYMENT_REQUIRED or UNRESTRICTED | String getPayeePreferred() | setPayeePreferred(String payeePreferred) |
| `PayerId` | `String` | Optional | The unique ID associated with the payer. | String getPayerId() | setPayerId(String payerId) |
| `PayerSelected` | `String` | Optional | PAYPAL or PAYPAL_CREDIT | String getPayerSelected() | setPayerSelected(String payerSelected) |
| `RecurringDetailReference` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token. | String getRecurringDetailReference() | setRecurringDetailReference(String recurringDetailReference) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `StoredPaymentMethodId` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token.<br><br>**Constraints**: *Maximum Length*: `64` | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |
| `Subtype` | [`Subtype`](../../doc/models/subtype.md) | Optional | The type of flow to initiate. | Subtype getSubtype() | setSubtype(Subtype subtype) |
| `Type` | `String` | Required, Constant | **paypal**<br><br>**Value**: `"paypal"` | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "type": "paypal",
  "checkoutAttemptId": "checkoutAttemptId2",
  "orderID": "orderID0",
  "payeePreferred": "payeePreferred6",
  "payerID": "payerID2",
  "payerSelected": "payerSelected2"
}
```

