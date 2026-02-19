
# Stored Payment Method 3

*This model accepts additional fields of type Object.*

## Structure

`StoredPaymentMethod3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `PixRecurring` | [`PixRecurring`](../../doc/models/pix-recurring.md) | Optional | - | PixRecurring getPixRecurring() | setPixRecurring(PixRecurring pixRecurring) |
| `RecurringDetailReference` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token. | String getRecurringDetailReference() | setRecurringDetailReference(String recurringDetailReference) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `StoredPaymentMethodId` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token.<br><br>**Constraints**: *Maximum Length*: `64` | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |
| `Type` | [`Type39`](../../doc/models/type-39.md) | Optional | The payment method type. | Type39 getType() | setType(Type39 type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "checkoutAttemptId": "checkoutAttemptId8",
  "pixRecurring": {
    "billingDate": "billingDate0",
    "businessDayOnly": false,
    "endsAt": "endsAt8",
    "frequency": "yearly",
    "minAmount": {
      "currency": "currency6",
      "value": 156
    }
  },
  "recurringDetailReference": "recurringDetailReference2",
  "sdkData": "sdkData8",
  "storedPaymentMethodId": "storedPaymentMethodId6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

