
# Payment Methods Response

## Structure

`PaymentMethodsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PaymentMethods` | [`List<PaymentMethod>`](../../doc/models/payment-method.md) | Optional | Detailed list of payment methods required to generate payment forms. | List<PaymentMethod> getPaymentMethods() | setPaymentMethods(List<PaymentMethod> paymentMethods) |
| `StoredPaymentMethods` | [`List<StoredPaymentMethod2>`](../../doc/models/stored-payment-method-2.md) | Optional | List of all stored payment methods. | List<StoredPaymentMethod2> getStoredPaymentMethods() | setStoredPaymentMethods(List<StoredPaymentMethod2> storedPaymentMethods) |

## Example (as JSON)

```json
{
  "paymentMethods": [
    {
      "apps": [
        {
          "id": "id6",
          "name": "name6"
        },
        {
          "id": "id6",
          "name": "name6"
        }
      ],
      "brand": "brand6",
      "brands": [
        "brands3"
      ],
      "configuration": {
        "key0": "configuration2",
        "key1": "configuration1",
        "key2": "configuration0"
      },
      "fundingSource": "debit"
    }
  ],
  "storedPaymentMethods": [
    {
      "bankAccountNumber": "bankAccountNumber2",
      "bankLocationId": "bankLocationId6",
      "brand": "brand6",
      "expiryMonth": "expiryMonth6",
      "expiryYear": "expiryYear6"
    },
    {
      "bankAccountNumber": "bankAccountNumber2",
      "bankLocationId": "bankLocationId6",
      "brand": "brand6",
      "expiryMonth": "expiryMonth6",
      "expiryYear": "expiryYear6"
    },
    {
      "bankAccountNumber": "bankAccountNumber2",
      "bankLocationId": "bankLocationId6",
      "brand": "brand6",
      "expiryMonth": "expiryMonth6",
      "expiryYear": "expiryYear6"
    }
  ]
}
```

