
# Forex Quote 2

The forex quote as returned in the response of the forex service.

## Structure

`ForexQuote2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Account` | `String` | Optional | The account name. | String getAccount() | setAccount(String account) |
| `AccountType` | `String` | Optional | The account type. | String getAccountType() | setAccountType(String accountType) |
| `BaseAmount` | [`Amount3`](../../doc/models/amount-3.md) | Optional | The base amount. | Amount3 getBaseAmount() | setBaseAmount(Amount3 baseAmount) |
| `BasePoints` | `int` | Required | The base points. | int getBasePoints() | setBasePoints(int basePoints) |
| `Buy` | [`Amount4`](../../doc/models/amount-4.md) | Optional | The buy rate. | Amount4 getBuy() | setBuy(Amount4 buy) |
| `Interbank` | [`Amount5`](../../doc/models/amount-5.md) | Optional | The interbank amount. | Amount5 getInterbank() | setInterbank(Amount5 interbank) |
| `Reference` | `String` | Optional | The reference assigned to the forex quote request. | String getReference() | setReference(String reference) |
| `Sell` | [`Amount6`](../../doc/models/amount-6.md) | Optional | The sell rate. | Amount6 getSell() | setSell(Amount6 sell) |
| `Signature` | `String` | Optional | The signature to validate the integrity. | String getSignature() | setSignature(String signature) |
| `Source` | `String` | Optional | The source of the forex quote. | String getSource() | setSource(String source) |
| `Type` | `String` | Optional | The type of forex. | String getType() | setType(String type) |
| `ValidTill` | `LocalDateTime` | Required | The date until which the forex quote is valid. | LocalDateTime getValidTill() | setValidTill(LocalDateTime validTill) |

## Example (as JSON)

```json
{
  "account": "account4",
  "accountType": "accountType4",
  "baseAmount": {
    "currency": "currency8",
    "value": 202
  },
  "basePoints": 208,
  "buy": {
    "currency": "currency2",
    "value": 72
  },
  "interbank": {
    "currency": "currency4",
    "value": 244
  },
  "validTill": "2016-03-13T12:52:32.123Z"
}
```

