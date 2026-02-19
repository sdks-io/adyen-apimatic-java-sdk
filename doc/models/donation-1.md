
# Donation 1

The object that contains the details of the donation.

## Structure

`Donation1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Currency` | `String` | Required | The three-character [ISO currency code](https://docs.adyen.com/development-resources/currency-codes/). | String getCurrency() | setCurrency(String currency) |
| `DonationType` | `String` | Required | The [type of donation](https://docs.adyen.com/online-payments/donations/#donation-types).<br><br>Possible values:<br><br>* **roundup**: a donation where the original transaction amount is rounded up as a donation.<br>* **fixedAmounts**: a donation where you show fixed donations amounts that the shopper can select from. | String getDonationType() | setDonationType(String donationType) |
| `MaxRoundupAmount` | `Long` | Optional | The maximum amount a transaction can be rounded up to make a donation. This field is only present when `donationType` is **roundup**. | Long getMaxRoundupAmount() | setMaxRoundupAmount(Long maxRoundupAmount) |
| `Type` | `String` | Required | The [type of donation](https://docs.adyen.com/online-payments/donations/#donation-types).<br><br>Possible values:<br><br>* **roundup**: a donation where the original transaction amount is rounded up as a donation.<br>* **fixedAmounts**: a donation where you show fixed donation amounts that the shopper can select from. | String getType() | setType(String type) |
| `Values` | `List<Long>` | Optional | The fixed donation amounts in [minor units](https://docs.adyen.com/development-resources/currency-codes//#minor-units). This field is only present when `donationType` is **fixedAmounts**. | List<Long> getValues() | setValues(List<Long> values) |

## Example (as JSON)

```json
{
  "currency": "currency4",
  "donationType": "donationType6",
  "maxRoundupAmount": 28,
  "type": "type6",
  "values": [
    216
  ]
}
```

