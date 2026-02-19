
# Payment Refund Response

## Structure

`PaymentRefundResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | [`Amount38`](../../doc/models/amount-38.md) | Required | The refund amount. | Amount38 getAmount() | setAmount(Amount38 amount) |
| `CapturePspReference` | `String` | Optional | This is only available for PayPal refunds. The [`pspReference`](https://docs.adyen.com/api-explorer/Checkout/latest/post/payments#responses-200-pspReference) of the specific capture to refund. | String getCapturePspReference() | setCapturePspReference(String capturePspReference) |
| `LineItems` | [`List<LineItem>`](../../doc/models/line-item.md) | Optional | Price and product information of the refunded items, required for [partial refunds](https://docs.adyen.com/online-payments/refund#refund-a-payment).<br><br>> This field is required for partial refunds with 3x 4x Oney, Affirm, Afterpay, Atome, Clearpay, Klarna, Ratepay, Walley, and Zip. | List<LineItem> getLineItems() | setLineItems(List<LineItem> lineItems) |
| `MerchantAccount` | `String` | Required | The merchant account that is used to process the payment. | String getMerchantAccount() | setMerchantAccount(String merchantAccount) |
| `MerchantRefundReason` | [`MerchantRefundReason1`](../../doc/models/merchant-refund-reason-1.md) | Optional | Your reason for the refund request. | MerchantRefundReason1 getMerchantRefundReason() | setMerchantRefundReason(MerchantRefundReason1 merchantRefundReason) |
| `PaymentPspReference` | `String` | Required | The [`pspReference`](https://docs.adyen.com/api-explorer/Checkout/latest/post/payments#responses-200-pspReference) of the payment to refund. | String getPaymentPspReference() | setPaymentPspReference(String paymentPspReference) |
| `PspReference` | `String` | Required | Adyen's 16-character reference associated with the refund request. | String getPspReference() | setPspReference(String pspReference) |
| `Reference` | `String` | Optional | Your reference for the refund request. | String getReference() | setReference(String reference) |
| `Splits` | [`List<Split>`](../../doc/models/split.md) | Optional | An array of objects specifying how the amount should be split between accounts when using Adyen for Platforms. For more information, see how to process payments for [marketplaces](https://docs.adyen.com/marketplaces/split-payments) or [platforms](https://docs.adyen.com/platforms/online-payments/split-payments/). | List<Split> getSplits() | setSplits(List<Split> splits) |
| `Status` | `String` | Required, Constant | The status of your request. This will always have the value **received**.<br><br>**Value**: `"received"` | String getStatus() | setStatus(String status) |
| `Store` | `String` | Optional | The online store or [physical store](https://docs.adyen.com/point-of-sale/design-your-integration/determine-account-structure/#create-stores) that is processing the refund. This must be the same as the store name configured in your Customer Area.  Otherwise, you get an error and the refund fails. | String getStore() | setStore(String store) |

## Example (as JSON)

```json
{
  "amount": {
    "currency": "currency2",
    "value": 110
  },
  "merchantAccount": "merchantAccount8",
  "paymentPspReference": "paymentPspReference4",
  "pspReference": "pspReference8",
  "status": "received",
  "capturePspReference": "capturePspReference4",
  "lineItems": [
    {
      "amountExcludingTax": 38,
      "amountIncludingTax": 148,
      "brand": "brand6",
      "color": "color6",
      "description": "description2"
    },
    {
      "amountExcludingTax": 38,
      "amountIncludingTax": 148,
      "brand": "brand6",
      "color": "color6",
      "description": "description2"
    },
    {
      "amountExcludingTax": 38,
      "amountIncludingTax": 148,
      "brand": "brand6",
      "color": "color6",
      "description": "description2"
    }
  ],
  "merchantRefundReason": "CUSTOMER REQUEST",
  "reference": "reference2",
  "splits": [
    {
      "account": "account2",
      "amount": {
        "currency": "currency2",
        "value": 110
      },
      "description": "description2",
      "reference": "reference2",
      "type": "Default"
    },
    {
      "account": "account2",
      "amount": {
        "currency": "currency2",
        "value": 110
      },
      "description": "description2",
      "reference": "reference2",
      "type": "Default"
    },
    {
      "account": "account2",
      "amount": {
        "currency": "currency2",
        "value": 110
      },
      "description": "description2",
      "reference": "reference2",
      "type": "Default"
    }
  ]
}
```

