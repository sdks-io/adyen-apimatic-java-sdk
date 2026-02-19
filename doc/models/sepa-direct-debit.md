
# Sepa Direct Debit

*This model accepts additional fields of type Object.*

## Structure

`SepaDirectDebit`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `DueDate` | `String` | Optional | The date that the the shopper's bank account is charged. | String getDueDate() | setDueDate(String dueDate) |
| `Iban` | `String` | Required | The International Bank Account Number (IBAN). | String getIban() | setIban(String iban) |
| `OwnerName` | `String` | Required | The name of the bank account holder. | String getOwnerName() | setOwnerName(String ownerName) |
| `RecurringDetailReference` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token. | String getRecurringDetailReference() | setRecurringDetailReference(String recurringDetailReference) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `StoredPaymentMethodId` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token.<br><br>**Constraints**: *Maximum Length*: `64` | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |
| `TransferInstrumentId` | `String` | Optional | The unique identifier of your user's verified transfer instrument, which you can use to top up their balance accounts. | String getTransferInstrumentId() | setTransferInstrumentId(String transferInstrumentId) |
| `Type` | [`Type45`](../../doc/models/type-45.md) | Optional | **sepadirectdebit**<br><br>**Default**: `Type45.SEPADIRECTDEBIT` | Type45 getType() | setType(Type45 type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "iban": "iban4",
  "ownerName": "ownerName4",
  "type": "sepadirectdebit",
  "checkoutAttemptId": "checkoutAttemptId6",
  "dueDate": "dueDate6",
  "recurringDetailReference": "recurringDetailReference0",
  "sdkData": "sdkData0",
  "storedPaymentMethodId": "storedPaymentMethodId4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

