
# Pay To

## Structure

`PayTo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `RecurringDetailReference` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token. | String getRecurringDetailReference() | setRecurringDetailReference(String recurringDetailReference) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `ShopperAccountIdentifier` | `String` | Optional | The shopper's banking details or payId reference, used to complete payment. | String getShopperAccountIdentifier() | setShopperAccountIdentifier(String shopperAccountIdentifier) |
| `StoredPaymentMethodId` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token.<br><br>**Constraints**: *Maximum Length*: `64` | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |
| `Type` | [`Type36`](../../doc/models/type-36.md) | Optional | **payto**<br><br>**Default**: `Type36.PAYTO` | Type36 getType() | setType(Type36 type) |

## Example (as JSON)

```json
{
  "type": "payto",
  "checkoutAttemptId": "checkoutAttemptId2",
  "recurringDetailReference": "recurringDetailReference6",
  "sdkData": "sdkData4",
  "shopperAccountIdentifier": "shopperAccountIdentifier6",
  "storedPaymentMethodId": "storedPaymentMethodId0"
}
```

