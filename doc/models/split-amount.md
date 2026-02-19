
# Split Amount

## Structure

`SplitAmount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Currency` | `String` | Optional | The three-character [ISO currency code](https://docs.adyen.com/development-resources/currency-codes). By default, this is the original payment currency.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | String getCurrency() | setCurrency(String currency) |
| `Value` | `long` | Required | The value of the split amount, in [minor units](https://docs.adyen.com/development-resources/currency-codes). | long getValue() | setValue(long value) |

## Example (as JSON)

```json
{
  "currency": "currency8",
  "value": 54
}
```

