
# Affirm Info 1

Details to provide if `type` is **affirm**.

## Structure

`AffirmInfo1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PricePlan` | [`PricePlan`](../../doc/models/price-plan.md) | Optional | Merchant price plan | PricePlan getPricePlan() | setPricePlan(PricePlan pricePlan) |
| `SupportEmail` | `String` | Required | Merchant support email | String getSupportEmail() | setSupportEmail(String supportEmail) |

## Example (as JSON)

```json
{
  "pricePlan": "GOLD",
  "supportEmail": "supportEmail0"
}
```

