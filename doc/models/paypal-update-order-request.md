
# Paypal Update Order Request

## Structure

`PaypalUpdateOrderRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | [`Amount43`](../../doc/models/amount-43.md) | Optional | The updated final payment amount. This amount is the item total plus the shipping costs of the selected `deliveryMethod`. | Amount43 getAmount() | setAmount(Amount43 amount) |
| `DeliveryMethods` | [`List<DeliveryMethod>`](../../doc/models/delivery-method.md) | Optional | The list of new delivery methods and the cost of each. | List<DeliveryMethod> getDeliveryMethods() | setDeliveryMethods(List<DeliveryMethod> deliveryMethods) |
| `PaymentData` | `String` | Optional | The `paymentData` from the client side. This value changes every time you make a `/paypal/updateOrder` request. | String getPaymentData() | setPaymentData(String paymentData) |
| `PspReference` | `String` | Optional | The original `pspReference` from the `/payments` response. | String getPspReference() | setPspReference(String pspReference) |
| `SessionId` | `String` | Optional | The original `sessionId` from the `/sessions` response. | String getSessionId() | setSessionId(String sessionId) |
| `TaxTotal` | [`TaxTotal2`](../../doc/models/tax-total-2.md) | Optional | Total tax amount from the order. | TaxTotal2 getTaxTotal() | setTaxTotal(TaxTotal2 taxTotal) |

## Example (as JSON)

```json
{
  "amount": {
    "currency": "currency2",
    "value": 110
  },
  "deliveryMethods": [
    {
      "amount": {
        "currency": "currency2",
        "value": 110
      },
      "description": "description6",
      "reference": "reference2",
      "selected": false,
      "type": "Shipping"
    }
  ],
  "paymentData": "paymentData0",
  "pspReference": "pspReference0",
  "sessionId": "sessionId6"
}
```

