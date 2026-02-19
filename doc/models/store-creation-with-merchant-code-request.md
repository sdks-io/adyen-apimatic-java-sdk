
# Store Creation With Merchant Code Request

## Structure

`StoreCreationWithMerchantCodeRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Address` | [`StoreLocation1`](../../doc/models/store-location-1.md) | Required | The address of the store. | StoreLocation1 getAddress() | setAddress(StoreLocation1 address) |
| `BusinessLineIds` | `List<String>` | Optional | The unique identifiers of the [business lines](https://docs.adyen.com/api-explorer/legalentity/latest/post/businessLines#responses-200-id) that the store is associated with.<br>If not specified, the business line of the merchant account is used. Required when there are multiple business lines under the merchant account. | List<String> getBusinessLineIds() | setBusinessLineIds(List<String> businessLineIds) |
| `Description` | `String` | Required | Your description of the store. | String getDescription() | setDescription(String description) |
| `ExternalReferenceId` | `String` | Optional | The unique identifier of the store, used by certain payment methods and tax authorities.<br><br>Required for CNPJ in Brazil, in the format 00.000.000/0000-00 separated by dots, slashes, hyphens, or without separators.<br><br>Optional for SIRET in France, up to 14 digits.<br><br>Optional for Zip in Australia, up to 50 digits. | String getExternalReferenceId() | setExternalReferenceId(String externalReferenceId) |
| `LocalizedInformation` | [`LocalizedInformation2`](../../doc/models/localized-information-2.md) | Optional | Localized information about the store. | LocalizedInformation2 getLocalizedInformation() | setLocalizedInformation(LocalizedInformation2 localizedInformation) |
| `MerchantId` | `String` | Required | The unique identifier of the merchant account that the store belongs to. | String getMerchantId() | setMerchantId(String merchantId) |
| `PhoneNumber` | `String` | Required | The phone number of the store, including '+' and country code in the [E.164](https://en.wikipedia.org/wiki/E.164) format. If passed in a different format, we convert and validate the phone number against E.164. | String getPhoneNumber() | setPhoneNumber(String phoneNumber) |
| `Reference` | `String` | Optional | Your reference to recognize the store by. Also known as the store code.<br>Allowed characters: lowercase and uppercase letters without diacritics, numbers 0 through 9, hyphen (-), and underscore (_).<br><br>If you do not provide a reference in your POST request, it is populated with the Adyen-generated [id](https://docs.adyen.com/api-explorer/Management/latest/post/stores#responses-200-id). | String getReference() | setReference(String reference) |
| `ShopperStatement` | `String` | Required | The store name to be shown on the shopper's bank or credit card statement and on the shopper receipt.<br>Maximum length: 22 characters; can't be all numbers. | String getShopperStatement() | setShopperStatement(String shopperStatement) |
| `SplitConfiguration` | [`StoreSplitConfiguration1`](../../doc/models/store-split-configuration-1.md) | Optional | Rules for Adyen for Platforms merchants to split the transaction amount and fees. | StoreSplitConfiguration1 getSplitConfiguration() | setSplitConfiguration(StoreSplitConfiguration1 splitConfiguration) |
| `SubMerchantData` | [`SubMerchantData1`](../../doc/models/sub-merchant-data-1.md) | Optional | The sub-merchant data relevant for registered payment facilitators transacting on standalone terminals. | SubMerchantData1 getSubMerchantData() | setSubMerchantData(SubMerchantData1 subMerchantData) |

## Example (as JSON)

```json
{
  "address": {
    "city": "city6",
    "country": "country0",
    "line1": "line18",
    "line2": "line20",
    "line3": "line38",
    "postalCode": "postalCode8"
  },
  "businessLineIds": [
    "businessLineIds0"
  ],
  "description": "description6",
  "externalReferenceId": "externalReferenceId4",
  "localizedInformation": {
    "localShopperStatement": [
      {
        "script": "script4",
        "value": "value6"
      },
      {
        "script": "script4",
        "value": "value6"
      },
      {
        "script": "script4",
        "value": "value6"
      }
    ]
  },
  "merchantId": "merchantId2",
  "phoneNumber": "phoneNumber4",
  "reference": "reference2",
  "shopperStatement": "shopperStatement0",
  "splitConfiguration": {
    "balanceAccountId": "balanceAccountId8",
    "splitConfigurationId": "splitConfigurationId4"
  }
}
```

