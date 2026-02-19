
# Amounts

## Structure

`Amounts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Currency` | `String` | Required | The three-character [ISO currency code](https://docs.adyen.com/development-resources/currency-codes/). | String getCurrency() | setCurrency(String currency) |
| `Values` | `List<Long>` | Required | The amounts of the donation (in [minor units](https://docs.adyen.com/development-resources/currency-codes/)). | List<Long> getValues() | setValues(List<Long> values) |

## Example (as JSON)

```json
{
  "currency": "currency0",
  "values": [
    214,
    213
  ]
}
```

