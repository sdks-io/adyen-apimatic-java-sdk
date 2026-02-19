
# Pay U

## Structure

`PayU`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `RecurringDetailReference` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token. | String getRecurringDetailReference() | setRecurringDetailReference(String recurringDetailReference) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `ShopperNotificationReference` | `String` | Optional | The `shopperNotificationReference` returned in the response when you requested to notify the shopper. Used for recurring payment only. | String getShopperNotificationReference() | setShopperNotificationReference(String shopperNotificationReference) |
| `StoredPaymentMethodId` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token.<br><br>**Constraints**: *Maximum Length*: `64` | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |
| `Type` | `String` | Required, Constant | **payu_IN_upi**<br><br>**Value**: `"payu_IN_upi"` | String getType() | setType(String type) |
| `VirtualPaymentAddress` | `String` | Optional | The virtual payment address for UPI. | String getVirtualPaymentAddress() | setVirtualPaymentAddress(String virtualPaymentAddress) |

## Example (as JSON)

```json
{
  "type": "payu_IN_upi",
  "checkoutAttemptId": "checkoutAttemptId8",
  "recurringDetailReference": "recurringDetailReference2",
  "sdkData": "sdkData8",
  "shopperNotificationReference": "shopperNotificationReference2",
  "storedPaymentMethodId": "storedPaymentMethodId6"
}
```

