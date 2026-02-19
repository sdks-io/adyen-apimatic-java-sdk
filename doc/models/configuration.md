
# Configuration

## Structure

`Configuration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Brand` | `String` | Required | Payment method, like **eftpos_australia** or **mc**. See the [possible values](https://docs.adyen.com/development-resources/paymentmethodvariant#management-api). | String getBrand() | setBrand(String brand) |
| `Commercial` | `Boolean` | Optional | Set to **true** to apply surcharges only to commercial/business cards. | Boolean getCommercial() | setCommercial(Boolean commercial) |
| `Country` | `List<String>` | Optional | The country/region of the card issuer. If used, the surcharge settings only apply to the card issued in that country/region. | List<String> getCountry() | setCountry(List<String> country) |
| `Currencies` | [`List<Currency>`](../../doc/models/currency.md) | Required | Currency and percentage or amount of the surcharge. | List<Currency> getCurrencies() | setCurrencies(List<Currency> currencies) |
| `Sources` | `List<String>` | Optional | Funding source. Possible values:<br><br>* **Credit**<br>* **Debit** | List<String> getSources() | setSources(List<String> sources) |

## Example (as JSON)

```json
{
  "brand": "brand6",
  "currencies": [
    {
      "amount": 208,
      "currencyCode": "currencyCode6",
      "maxAmount": 98,
      "percentage": 191.04
    }
  ],
  "commercial": false,
  "country": [
    "country3",
    "country4",
    "country5"
  ],
  "sources": [
    "sources4"
  ]
}
```

