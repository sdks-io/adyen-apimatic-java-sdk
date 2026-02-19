
# Surcharge 1

## Structure

`Surcharge1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AskConfirmation` | `Boolean` | Optional | Show the surcharge details on the terminal, so the shopper can confirm. | Boolean getAskConfirmation() | setAskConfirmation(Boolean askConfirmation) |
| `Configurations` | [`List<Configuration>`](../../doc/models/configuration.md) | Optional | Surcharge fees or percentages for specific cards, funding sources (credit or debit), and currencies. | List<Configuration> getConfigurations() | setConfigurations(List<Configuration> configurations) |
| `ExcludeGratuityFromSurcharge` | `Boolean` | Optional | Exclude the tip amount from the surcharge calculation. | Boolean getExcludeGratuityFromSurcharge() | setExcludeGratuityFromSurcharge(Boolean excludeGratuityFromSurcharge) |

## Example (as JSON)

```json
{
  "askConfirmation": false,
  "configurations": [
    {
      "brand": "brand4",
      "commercial": false,
      "country": [
        "country1",
        "country2"
      ],
      "currencies": [
        {
          "amount": 208,
          "currencyCode": "currencyCode6",
          "maxAmount": 98,
          "percentage": 191.04
        },
        {
          "amount": 208,
          "currencyCode": "currencyCode6",
          "maxAmount": 98,
          "percentage": 191.04
        },
        {
          "amount": 208,
          "currencyCode": "currencyCode6",
          "maxAmount": 98,
          "percentage": 191.04
        }
      ],
      "sources": [
        "sources8",
        "sources9"
      ]
    },
    {
      "brand": "brand4",
      "commercial": false,
      "country": [
        "country1",
        "country2"
      ],
      "currencies": [
        {
          "amount": 208,
          "currencyCode": "currencyCode6",
          "maxAmount": 98,
          "percentage": 191.04
        },
        {
          "amount": 208,
          "currencyCode": "currencyCode6",
          "maxAmount": 98,
          "percentage": 191.04
        },
        {
          "amount": 208,
          "currencyCode": "currencyCode6",
          "maxAmount": 98,
          "percentage": 191.04
        }
      ],
      "sources": [
        "sources8",
        "sources9"
      ]
    },
    {
      "brand": "brand4",
      "commercial": false,
      "country": [
        "country1",
        "country2"
      ],
      "currencies": [
        {
          "amount": 208,
          "currencyCode": "currencyCode6",
          "maxAmount": 98,
          "percentage": 191.04
        },
        {
          "amount": 208,
          "currencyCode": "currencyCode6",
          "maxAmount": 98,
          "percentage": 191.04
        },
        {
          "amount": 208,
          "currencyCode": "currencyCode6",
          "maxAmount": 98,
          "percentage": 191.04
        }
      ],
      "sources": [
        "sources8",
        "sources9"
      ]
    }
  ],
  "excludeGratuityFromSurcharge": false
}
```

