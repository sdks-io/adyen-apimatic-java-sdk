
# Stored Payment Method 2

## Structure

`StoredPaymentMethod2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BankAccountNumber` | `String` | Optional | The bank account number (without separators). | String getBankAccountNumber() | setBankAccountNumber(String bankAccountNumber) |
| `BankLocationId` | `String` | Optional | The location id of the bank. The field value is `nil` in most cases. | String getBankLocationId() | setBankLocationId(String bankLocationId) |
| `Brand` | `String` | Optional | The brand of the card. | String getBrand() | setBrand(String brand) |
| `ExpiryMonth` | `String` | Optional | The two-digit month when the card expires | String getExpiryMonth() | setExpiryMonth(String expiryMonth) |
| `ExpiryYear` | `String` | Optional | The last two digits of the year the card expires. For example, **22** for the year 2022. | String getExpiryYear() | setExpiryYear(String expiryYear) |
| `HolderName` | `String` | Optional | The unique payment method code. | String getHolderName() | setHolderName(String holderName) |
| `Iban` | `String` | Optional | The IBAN of the bank account. | String getIban() | setIban(String iban) |
| `Id` | `String` | Optional | A unique identifier of this stored payment method. | String getId() | setId(String id) |
| `Label` | `String` | Optional | The shopper’s issuer account label | String getLabel() | setLabel(String label) |
| `LastFour` | `String` | Optional | The last four digits of the PAN. | String getLastFour() | setLastFour(String lastFour) |
| `Name` | `String` | Optional | The display name of the stored payment method. | String getName() | setName(String name) |
| `NetworkTxReference` | `String` | Optional | Returned in the response if you are not tokenizing with Adyen and are using the Merchant-initiated transactions (MIT) framework from Mastercard or Visa.<br><br>This contains either the Mastercard Trace ID or the Visa Transaction ID. | String getNetworkTxReference() | setNetworkTxReference(String networkTxReference) |
| `OwnerName` | `String` | Optional | The name of the bank account holder. | String getOwnerName() | setOwnerName(String ownerName) |
| `ShopperEmail` | `String` | Optional | The shopper’s email address. | String getShopperEmail() | setShopperEmail(String shopperEmail) |
| `SupportedRecurringProcessingModels` | `List<String>` | Optional | The supported recurring processing models for this stored payment method. | List<String> getSupportedRecurringProcessingModels() | setSupportedRecurringProcessingModels(List<String> supportedRecurringProcessingModels) |
| `SupportedShopperInteractions` | `List<String>` | Optional | The supported shopper interactions for this stored payment method. | List<String> getSupportedShopperInteractions() | setSupportedShopperInteractions(List<String> supportedShopperInteractions) |
| `Type` | `String` | Optional | The type of payment method. | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "bankAccountNumber": "bankAccountNumber2",
  "bankLocationId": "bankLocationId4",
  "brand": "brand6",
  "expiryMonth": "expiryMonth6",
  "expiryYear": "expiryYear4"
}
```

