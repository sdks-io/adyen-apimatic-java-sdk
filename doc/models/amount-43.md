
# Amount 43

The updated final payment amount. This amount is the item total plus the shipping costs of the selected `deliveryMethod`.

## Structure

`Amount43`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Currency` | `String` | Required | The three-character [ISO currency code](https://docs.adyen.com/development-resources/currency-codes#currency-codes) of the amount.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | String getCurrency() | setCurrency(String currency) |
| `Value` | `long` | Required | The numeric value of the amount, in [minor units](https://docs.adyen.com/development-resources/currency-codes#minor-units). | long getValue() | setValue(long value) |

## Example (as JSON)

```json
{
  "currency": "currency0",
  "value": 164
}
```

