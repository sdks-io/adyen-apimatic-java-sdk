
# Svs Info 1

Details to provide if `type` is **svs**.

## Structure

`SvsInfo1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AuthorisationMid` | `String` | Required | The merchant ID (MID) that the acquirer recognizes you by. | String getAuthorisationMid() | setAuthorisationMid(String authorisationMid) |
| `CurrencyCode` | `String` | Required | The three-character ISO currency code, example **USD** | String getCurrencyCode() | setCurrencyCode(String currencyCode) |

## Example (as JSON)

```json
{
  "authorisationMid": "authorisationMid0",
  "currencyCode": "currencyCode4"
}
```

