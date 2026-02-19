
# Minor Units Monetary Value

## Structure

`MinorUnitsMonetaryValue`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | `Integer` | Optional | The transaction amount, in [minor units](https://docs.adyen.com/development-resources/currency-codes). | Integer getAmount() | setAmount(Integer amount) |
| `CurrencyCode` | `String` | Optional | The three-character [ISO currency code](https://docs.adyen.com/development-resources/currency-codes). | String getCurrencyCode() | setCurrencyCode(String currencyCode) |

## Example (as JSON)

```json
{
  "amount": 196,
  "currencyCode": "currencyCode0"
}
```

