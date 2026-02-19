
# Terminal Product Price

## Structure

`TerminalProductPrice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Currency` | `String` | Optional | The three-character [ISO currency code](https://docs.adyen.com/development-resources/currency-codes). | String getCurrency() | setCurrency(String currency) |
| `Value` | `Double` | Optional | The price of the item. | Double getValue() | setValue(Double value) |

## Example (as JSON)

```json
{
  "currency": "currency6",
  "value": 47.38
}
```

