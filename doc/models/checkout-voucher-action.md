
# Checkout Voucher Action

## Structure

`CheckoutVoucherAction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AlternativeReference` | `String` | Optional | The voucher alternative reference code. | String getAlternativeReference() | setAlternativeReference(String alternativeReference) |
| `CollectionInstitutionNumber` | `String` | Optional | A collection institution number (store number) for Econtext Pay-Easy ATM. | String getCollectionInstitutionNumber() | setCollectionInstitutionNumber(String collectionInstitutionNumber) |
| `DownloadUrl` | `String` | Optional | The URL to download the voucher. | String getDownloadUrl() | setDownloadUrl(String downloadUrl) |
| `Entity` | `String` | Optional | An entity number of Multibanco. | String getEntity() | setEntity(String entity) |
| `ExpiresAt` | `String` | Optional | The date time of the voucher expiry. | String getExpiresAt() | setExpiresAt(String expiresAt) |
| `InitialAmount` | [`Amount13`](../../doc/models/amount-13.md) | Optional | The initial amount. | Amount13 getInitialAmount() | setInitialAmount(Amount13 initialAmount) |
| `InstructionsUrl` | `String` | Optional | The URL to the detailed instructions to make payment using the voucher. | String getInstructionsUrl() | setInstructionsUrl(String instructionsUrl) |
| `Issuer` | `String` | Optional | The issuer of the voucher. | String getIssuer() | setIssuer(String issuer) |
| `MaskedTelephoneNumber` | `String` | Optional | The shopper telephone number (partially masked). | String getMaskedTelephoneNumber() | setMaskedTelephoneNumber(String maskedTelephoneNumber) |
| `MerchantName` | `String` | Optional | The merchant name. | String getMerchantName() | setMerchantName(String merchantName) |
| `MerchantReference` | `String` | Optional | The merchant reference. | String getMerchantReference() | setMerchantReference(String merchantReference) |
| `PassCreationToken` | `String` | Optional | A Base64-encoded token containing all properties of the voucher. For iOS, you can use this to pass a voucher to Apple Wallet. | String getPassCreationToken() | setPassCreationToken(String passCreationToken) |
| `PaymentData` | `String` | Optional | Encoded payment data. | String getPaymentData() | setPaymentData(String paymentData) |
| `PaymentMethodType` | `String` | Optional | Specifies the payment method. | String getPaymentMethodType() | setPaymentMethodType(String paymentMethodType) |
| `Reference` | `String` | Optional | The voucher reference code. | String getReference() | setReference(String reference) |
| `ShopperEmail` | `String` | Optional | The shopper email. | String getShopperEmail() | setShopperEmail(String shopperEmail) |
| `ShopperName` | `String` | Optional | The shopper name. | String getShopperName() | setShopperName(String shopperName) |
| `Surcharge` | [`Amount14`](../../doc/models/amount-14.md) | Optional | The surcharge amount. | Amount14 getSurcharge() | setSurcharge(Amount14 surcharge) |
| `TotalAmount` | [`Amount15`](../../doc/models/amount-15.md) | Optional | The total amount (initial plus surcharge amount). | Amount15 getTotalAmount() | setTotalAmount(Amount15 totalAmount) |
| `Type` | `String` | Required, Constant | **voucher**<br><br>**Value**: `"voucher"` | String getType() | setType(String type) |
| `Url` | `String` | Optional | Specifies the URL to redirect to. | String getUrl() | setUrl(String url) |

## Example (as JSON)

```json
{
  "type": "voucher",
  "alternativeReference": "alternativeReference4",
  "collectionInstitutionNumber": "collectionInstitutionNumber2",
  "downloadUrl": "downloadUrl4",
  "entity": "entity4",
  "expiresAt": "expiresAt2"
}
```

