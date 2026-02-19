
# Store and Forward 1

Settings for store-and-forward offline payments. The `maxAmount`, `maxPayments`, and `supportedCardTypes` parameters must be configured, either in the request or inherited from a higher level in your account structure.

## Structure

`StoreAndForward1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MaxAmount` | [`List<MinorUnitsMonetaryValue>`](../../doc/models/minor-units-monetary-value.md) | Optional | The maximum amount that the terminal accepts for a single store-and-forward payment. | List<MinorUnitsMonetaryValue> getMaxAmount() | setMaxAmount(List<MinorUnitsMonetaryValue> maxAmount) |
| `MaxPayments` | `Integer` | Optional | The maximum number of store-and-forward transactions per terminal that you can process while offline. | Integer getMaxPayments() | setMaxPayments(Integer maxPayments) |
| `SupportedCardTypes` | [`SupportedCardTypes2`](../../doc/models/supported-card-types-2.md) | Optional | The type of card for which the terminal accepts store-and-forward payments. You can specify multiple card types. | SupportedCardTypes2 getSupportedCardTypes() | setSupportedCardTypes(SupportedCardTypes2 supportedCardTypes) |

## Example (as JSON)

```json
{
  "maxAmount": [
    {
      "amount": 50,
      "currencyCode": "currencyCode4"
    }
  ],
  "maxPayments": 134,
  "supportedCardTypes": {
    "credit": false,
    "debit": false,
    "deferredDebit": false,
    "prepaid": false,
    "unknown": false
  }
}
```

