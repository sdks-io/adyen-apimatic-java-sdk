
# Bacs Direct Debit

## Structure

`BacsDirectDebit`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BankAccountNumber` | `String` | Optional | The bank account number (without separators). | String getBankAccountNumber() | setBankAccountNumber(String bankAccountNumber) |
| `BankLocationId` | `String` | Optional | The bank routing number of the account. | String getBankLocationId() | setBankLocationId(String bankLocationId) |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `HolderName` | `String` | Optional | The name of the bank account holder. | String getHolderName() | setHolderName(String holderName) |
| `RecurringDetailReference` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token. | String getRecurringDetailReference() | setRecurringDetailReference(String recurringDetailReference) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `StoredPaymentMethodId` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token.<br><br>**Constraints**: *Maximum Length*: `64` | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |
| `TransferInstrumentId` | `String` | Optional | The unique identifier of your user's verified transfer instrument, which you can use to top up their balance accounts. | String getTransferInstrumentId() | setTransferInstrumentId(String transferInstrumentId) |
| `Type` | [`Type8`](../../doc/models/type-8.md) | Optional | **directdebit_GB**<br><br>**Default**: `Type8.DIRECTDEBIT_GB` | Type8 getType() | setType(Type8 type) |

## Example (as JSON)

```json
{
  "type": "directdebit_GB",
  "bankAccountNumber": "bankAccountNumber8",
  "bankLocationId": "bankLocationId2",
  "checkoutAttemptId": "checkoutAttemptId4",
  "holderName": "holderName4",
  "recurringDetailReference": "recurringDetailReference8"
}
```

