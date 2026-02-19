
# Ratepay

*This model accepts additional fields of type Object.*

## Structure

`Ratepay`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BillingAddress` | `String` | Optional | The address where to send the invoice. | String getBillingAddress() | setBillingAddress(String billingAddress) |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `DeliveryAddress` | `String` | Optional | The address where the goods should be delivered. | String getDeliveryAddress() | setDeliveryAddress(String deliveryAddress) |
| `PersonalDetails` | `String` | Optional | Shopper name, date of birth, phone number, and email address. | String getPersonalDetails() | setPersonalDetails(String personalDetails) |
| `RecurringDetailReference` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token. | String getRecurringDetailReference() | setRecurringDetailReference(String recurringDetailReference) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `StoredPaymentMethodId` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token.<br><br>**Constraints**: *Maximum Length*: `64` | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |
| `Type` | [`Type42`](../../doc/models/type-42.md) | Required | **ratepay**<br><br>**Default**: `Type42.RATEPAY` | Type42 getType() | setType(Type42 type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "type": "ratepay",
  "billingAddress": "billingAddress6",
  "checkoutAttemptId": "checkoutAttemptId4",
  "deliveryAddress": "deliveryAddress4",
  "personalDetails": "personalDetails6",
  "recurringDetailReference": "recurringDetailReference8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

