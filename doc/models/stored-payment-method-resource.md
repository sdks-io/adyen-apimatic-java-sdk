
# Stored Payment Method Resource

## Structure

`StoredPaymentMethodResource`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Brand` | `String` | Optional | The brand of the card. | String getBrand() | setBrand(String brand) |
| `CardBin` | `String` | Optional | The bank identification number (BIN) of the card. | String getCardBin() | setCardBin(String cardBin) |
| `ExpiryMonth` | `String` | Optional | The month the card expires. | String getExpiryMonth() | setExpiryMonth(String expiryMonth) |
| `ExpiryYear` | `String` | Optional | The last two digits of the year the card expires. For example, **22** for the year 2022. | String getExpiryYear() | setExpiryYear(String expiryYear) |
| `ExternalResponseCode` | `String` | Optional | The response code returned by an external system (for example after a provisioning operation). | String getExternalResponseCode() | setExternalResponseCode(String externalResponseCode) |
| `ExternalTokenReference` | `String` | Optional | The token reference of a linked token in an external system (for example a network token reference). | String getExternalTokenReference() | setExternalTokenReference(String externalTokenReference) |
| `HolderName` | `String` | Optional | The unique payment method code. | String getHolderName() | setHolderName(String holderName) |
| `Iban` | `String` | Optional | The IBAN of the bank account. | String getIban() | setIban(String iban) |
| `Id` | `String` | Optional | A unique identifier of this stored payment method. | String getId() | setId(String id) |
| `IssuerName` | `String` | Optional | The name of the issuer of token or card. | String getIssuerName() | setIssuerName(String issuerName) |
| `LastFour` | `String` | Optional | The last four digits of the PAN. | String getLastFour() | setLastFour(String lastFour) |
| `Mandate` | [`TokenMandate2`](../../doc/models/token-mandate-2.md) | Optional | Mandate details for the stored payment method. | TokenMandate2 getMandate() | setMandate(TokenMandate2 mandate) |
| `Name` | `String` | Optional | The display name of the stored payment method. | String getName() | setName(String name) |
| `NetworkTxReference` | `String` | Optional | Returned in the response if you are not tokenizing with Adyen and are using the Merchant-initiated transactions (MIT) framework from Mastercard or Visa.<br><br>This contains either the Mastercard Trace ID or the Visa Transaction ID. | String getNetworkTxReference() | setNetworkTxReference(String networkTxReference) |
| `OwnerName` | `String` | Optional | The name of the bank account holder. | String getOwnerName() | setOwnerName(String ownerName) |
| `ShopperEmail` | `String` | Optional | The shopper’s email address. | String getShopperEmail() | setShopperEmail(String shopperEmail) |
| `ShopperReference` | `String` | Optional | Your reference to uniquely identify this shopper, for example user ID or account ID. The value is case-sensitive and must be at least three characters.<br><br>> Your reference must not include personally identifiable information (PII) such as name or email address.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `256` | String getShopperReference() | setShopperReference(String shopperReference) |
| `SupportedRecurringProcessingModels` | `List<String>` | Optional | Defines a recurring payment type.<br>Allowed values:<br><br>* `Subscription` – A transaction for a fixed or variable amount, which follows a fixed schedule.<br>* `CardOnFile` – With a card-on-file (CoF) transaction, card details are stored to enable one-click or omnichannel journeys, or simply to streamline the checkout process. Any subscription not following a fixed schedule is also considered a card-on-file transaction.<br>* `UnscheduledCardOnFile` – An unscheduled card-on-file (UCoF) transaction is a transaction that occurs on a non-fixed schedule and/or have variable amounts. For example, automatic top-ups when a cardholder's balance drops below a certain amount. | List<String> getSupportedRecurringProcessingModels() | setSupportedRecurringProcessingModels(List<String> supportedRecurringProcessingModels) |
| `Type` | `String` | Optional | The type of payment method. | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "brand": "brand0",
  "cardBin": "cardBin2",
  "expiryMonth": "expiryMonth0",
  "expiryYear": "expiryYear0",
  "externalResponseCode": "externalResponseCode0"
}
```

