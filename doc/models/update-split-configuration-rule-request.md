
# Update Split Configuration Rule Request

## Structure

`UpdateSplitConfigurationRuleRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Currency` | `String` | Required | The currency condition that defines whether the split logic applies.<br>Its value must be a three-character [ISO currency code](https://en.wikipedia.org/wiki/ISO_4217). | String getCurrency() | setCurrency(String currency) |
| `FundingSource` | `String` | Required | The funding source of the payment method.<br><br>Possible values:<br><br>* **credit**<br>* **debit**<br>* **prepaid**<br>* **deferred_debit**<br>* **charged**<br>* **ANY** | String getFundingSource() | setFundingSource(String fundingSource) |
| `PaymentMethod` | `String` | Required | The payment method condition that defines whether the split logic applies.<br><br>Possible values:<br><br>* [Payment method variant](https://docs.adyen.com/development-resources/paymentmethodvariant): Apply the split logic for a specific payment method.<br>* **ANY**: Apply the split logic for all available payment methods. | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `ShopperInteraction` | `String` | Required | The sales channel condition that defines whether the split logic applies.<br><br>Possible values:<br><br>* **Ecommerce**: Online transactions where the cardholder is present.<br>* **ContAuth**: Card on file and/or subscription transactions, where the cardholder is known to the merchant (returning customer).<br>* **Moto**: Mail-order and telephone-order transactions where the customer is in contact with the merchant via email or telephone.<br>* **POS**: Point-of-sale transactions where the customer is physically present to make a payment using a secure payment terminal.<br>* **ANY**: All sales channels. | String getShopperInteraction() | setShopperInteraction(String shopperInteraction) |

## Example (as JSON)

```json
{
  "currency": "currency8",
  "fundingSource": "fundingSource4",
  "paymentMethod": "paymentMethod0",
  "shopperInteraction": "shopperInteraction8"
}
```

