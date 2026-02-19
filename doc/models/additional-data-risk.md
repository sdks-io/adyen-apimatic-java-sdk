
# Additional Data Risk

## Structure

`AdditionalDataRisk`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RiskdataCustomFieldName` | `String` | Optional | The data for your custom risk field. For more information, refer to [Create custom risk fields](https://docs.adyen.com/risk-management/configure-custom-risk-rules#step-1-create-custom-risk-fields). | String getRiskdataCustomFieldName() | setRiskdataCustomFieldName(String riskdataCustomFieldName) |
| `RiskdataBasketItemItemNrAmountPerItem` | `String` | Optional | The price of item in the basket, represented in [minor units](https://docs.adyen.com/development-resources/currency-codes). | String getRiskdataBasketItemItemNrAmountPerItem() | setRiskdataBasketItemItemNrAmountPerItem(String riskdataBasketItemItemNrAmountPerItem) |
| `RiskdataBasketItemItemNrBrand` | `String` | Optional | Brand of the item. | String getRiskdataBasketItemItemNrBrand() | setRiskdataBasketItemItemNrBrand(String riskdataBasketItemItemNrBrand) |
| `RiskdataBasketItemItemNrCategory` | `String` | Optional | Category of the item. | String getRiskdataBasketItemItemNrCategory() | setRiskdataBasketItemItemNrCategory(String riskdataBasketItemItemNrCategory) |
| `RiskdataBasketItemItemNrColor` | `String` | Optional | Color of the item. | String getRiskdataBasketItemItemNrColor() | setRiskdataBasketItemItemNrColor(String riskdataBasketItemItemNrColor) |
| `RiskdataBasketItemItemNrCurrency` | `String` | Optional | The three-character [ISO currency code](https://en.wikipedia.org/wiki/ISO_4217). | String getRiskdataBasketItemItemNrCurrency() | setRiskdataBasketItemItemNrCurrency(String riskdataBasketItemItemNrCurrency) |
| `RiskdataBasketItemItemNrItemId` | `String` | Optional | ID of the item. | String getRiskdataBasketItemItemNrItemId() | setRiskdataBasketItemItemNrItemId(String riskdataBasketItemItemNrItemId) |
| `RiskdataBasketItemItemNrManufacturer` | `String` | Optional | Manufacturer of the item. | String getRiskdataBasketItemItemNrManufacturer() | setRiskdataBasketItemItemNrManufacturer(String riskdataBasketItemItemNrManufacturer) |
| `RiskdataBasketItemItemNrProductTitle` | `String` | Optional | A text description of the product the invoice line refers to. | String getRiskdataBasketItemItemNrProductTitle() | setRiskdataBasketItemItemNrProductTitle(String riskdataBasketItemItemNrProductTitle) |
| `RiskdataBasketItemItemNrQuantity` | `String` | Optional | Quantity of the item purchased. | String getRiskdataBasketItemItemNrQuantity() | setRiskdataBasketItemItemNrQuantity(String riskdataBasketItemItemNrQuantity) |
| `RiskdataBasketItemItemNrReceiverEmail` | `String` | Optional | Email associated with the given product in the basket (usually in electronic gift cards). | String getRiskdataBasketItemItemNrReceiverEmail() | setRiskdataBasketItemItemNrReceiverEmail(String riskdataBasketItemItemNrReceiverEmail) |
| `RiskdataBasketItemItemNrSize` | `String` | Optional | Size of the item. | String getRiskdataBasketItemItemNrSize() | setRiskdataBasketItemItemNrSize(String riskdataBasketItemItemNrSize) |
| `RiskdataBasketItemItemNrSku` | `String` | Optional | [Stock keeping unit](https://en.wikipedia.org/wiki/Stock_keeping_unit). | String getRiskdataBasketItemItemNrSku() | setRiskdataBasketItemItemNrSku(String riskdataBasketItemItemNrSku) |
| `RiskdataBasketItemItemNrUpc` | `String` | Optional | [Universal Product Code](https://en.wikipedia.org/wiki/Universal_Product_Code). | String getRiskdataBasketItemItemNrUpc() | setRiskdataBasketItemItemNrUpc(String riskdataBasketItemItemNrUpc) |
| `RiskdataPromotionsPromotionItemNrPromotionCode` | `String` | Optional | Code of the promotion. | String getRiskdataPromotionsPromotionItemNrPromotionCode() | setRiskdataPromotionsPromotionItemNrPromotionCode(String riskdataPromotionsPromotionItemNrPromotionCode) |
| `RiskdataPromotionsPromotionItemNrPromotionDiscountAmount` | `String` | Optional | The discount amount of the promotion, represented in [minor units](https://docs.adyen.com/development-resources/currency-codes). | String getRiskdataPromotionsPromotionItemNrPromotionDiscountAmount() | setRiskdataPromotionsPromotionItemNrPromotionDiscountAmount(String riskdataPromotionsPromotionItemNrPromotionDiscountAmount) |
| `RiskdataPromotionsPromotionItemNrPromotionDiscountCurrency` | `String` | Optional | The three-character [ISO currency code](https://en.wikipedia.org/wiki/ISO_4217). | String getRiskdataPromotionsPromotionItemNrPromotionDiscountCurrency() | setRiskdataPromotionsPromotionItemNrPromotionDiscountCurrency(String riskdataPromotionsPromotionItemNrPromotionDiscountCurrency) |
| `RiskdataPromotionsPromotionItemNrPromotionDiscountPercentage` | `String` | Optional | Promotion's percentage discount. It is represented in percentage value and there is no need to include the '%' sign.<br><br>e.g. for a promotion discount of 30%, the value of the field should be 30. | String getRiskdataPromotionsPromotionItemNrPromotionDiscountPercentage() | setRiskdataPromotionsPromotionItemNrPromotionDiscountPercentage(String riskdataPromotionsPromotionItemNrPromotionDiscountPercentage) |
| `RiskdataPromotionsPromotionItemNrPromotionName` | `String` | Optional | Name of the promotion. | String getRiskdataPromotionsPromotionItemNrPromotionName() | setRiskdataPromotionsPromotionItemNrPromotionName(String riskdataPromotionsPromotionItemNrPromotionName) |
| `RiskdataRiskProfileReference` | `String` | Optional | Reference number of the risk profile that you want to apply to the payment. If not provided or left blank, the merchant-level account's default risk profile will be applied to the payment. For more information, see [dynamically assign a risk profile to a payment](https://docs.adyen.com/risk-management/create-and-use-risk-profiles#dynamically-assign-a-risk-profile-to-a-payment). | String getRiskdataRiskProfileReference() | setRiskdataRiskProfileReference(String riskdataRiskProfileReference) |
| `RiskdataSkipRisk` | `String` | Optional | If this parameter is provided with the value **true**, risk checks for the payment request are skipped and the transaction will not get a risk score. | String getRiskdataSkipRisk() | setRiskdataSkipRisk(String riskdataSkipRisk) |

## Example (as JSON)

```json
{
  "riskdata.[customFieldName]": "riskdata.[customFieldName]8",
  "riskdata.basket.item[itemNr].amountPerItem": "riskdata.basket.item[itemNr].amountPerItem6",
  "riskdata.basket.item[itemNr].brand": "riskdata.basket.item[itemNr].brand0",
  "riskdata.basket.item[itemNr].category": "riskdata.basket.item[itemNr].category8",
  "riskdata.basket.item[itemNr].color": "riskdata.basket.item[itemNr].color6"
}
```

