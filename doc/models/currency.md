
# Currency

## Structure

`Currency`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | `Integer` | Optional | Surcharge amount per transaction, in [minor units](https://docs.adyen.com/development-resources/currency-codes). | Integer getAmount() | setAmount(Integer amount) |
| `CurrencyCode` | `String` | Required | Three-character [ISO currency code](https://docs.adyen.com/development-resources/currency-codes). For example, **AUD**. | String getCurrencyCode() | setCurrencyCode(String currencyCode) |
| `MaxAmount` | `Integer` | Optional | The maximum surcharge amount per transaction, in [minor units](https://docs.adyen.com/development-resources/currency-codes). | Integer getMaxAmount() | setMaxAmount(Integer maxAmount) |
| `Percentage` | `Double` | Optional | Surcharge percentage per transaction. The maximum number of decimal places is two. For example, **1%** or **2.27%**. | Double getPercentage() | setPercentage(Double percentage) |

## Example (as JSON)

```json
{
  "amount": 66,
  "currencyCode": "currencyCode8",
  "maxAmount": 16,
  "percentage": 46.26
}
```

