
# Ach Direct Debit

## Structure

`AchDirectDebit`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountHolderType` | [`AccountHolderType`](../../doc/models/account-holder-type.md) | Optional | The account holder type (personal or business). | AccountHolderType getAccountHolderType() | setAccountHolderType(AccountHolderType accountHolderType) |
| `BankAccountNumber` | `String` | Optional | The bank account number (without separators). | String getBankAccountNumber() | setBankAccountNumber(String bankAccountNumber) |
| `BankAccountType` | [`BankAccountType`](../../doc/models/bank-account-type.md) | Optional | The bank account type (checking, savings...). | BankAccountType getBankAccountType() | setBankAccountType(BankAccountType bankAccountType) |
| `BankLocationId` | `String` | Optional | The bank routing number of the account. The field value is `nil` in most cases. | String getBankLocationId() | setBankLocationId(String bankLocationId) |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `EncryptedBankAccountNumber` | `String` | Optional | Encrypted bank account number. The bank account number (without separators). | String getEncryptedBankAccountNumber() | setEncryptedBankAccountNumber(String encryptedBankAccountNumber) |
| `EncryptedBankLocationId` | `String` | Optional | Encrypted location id. The bank routing number of the account. The field value is `nil` in most cases. | String getEncryptedBankLocationId() | setEncryptedBankLocationId(String encryptedBankLocationId) |
| `OwnerName` | `String` | Optional | The name of the bank account holder.<br>If you submit a name with non-Latin characters, we automatically replace some of them with corresponding Latin characters to meet the FATF recommendations. For example:<br><br>* χ12 is converted to ch12.<br>* üA is converted to euA.<br>* Peter Møller is converted to Peter Mller, because banks don't accept 'ø'.<br>  After replacement, the ownerName must have at least three alphanumeric characters (A-Z, a-z, 0-9), and at least one of them must be a valid Latin character (A-Z, a-z). For example:<br>* John17 - allowed.<br>* J17 - allowed.<br>* 171 - not allowed.<br>* John-7 - allowed.<br><br>> If provided details don't match the required format, the response returns the error message: 203 'Invalid bank account holder name'. | String getOwnerName() | setOwnerName(String ownerName) |
| `RecurringDetailReference` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token. | String getRecurringDetailReference() | setRecurringDetailReference(String recurringDetailReference) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `StoredPaymentMethodId` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token.<br><br>**Constraints**: *Maximum Length*: `64` | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |
| `TransferInstrumentId` | `String` | Optional | The unique identifier of your user's verified transfer instrument, which you can use to top up their balance accounts. | String getTransferInstrumentId() | setTransferInstrumentId(String transferInstrumentId) |
| `Type` | [`Type`](../../doc/models/type.md) | Optional | **ach**<br><br>**Default**: `Type.ACH` | Type getType() | setType(Type type) |

## Example (as JSON)

```json
{
  "type": "ach",
  "accountHolderType": "business",
  "bankAccountNumber": "bankAccountNumber8",
  "bankAccountType": "checking",
  "bankLocationId": "bankLocationId2",
  "checkoutAttemptId": "checkoutAttemptId4"
}
```

