
# Shopper Tax Info 2

The tax info of the shopper

## Structure

`ShopperTaxInfo2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TaxId` | `String` | Required | The tax-id of the shopper doing the transaction.<br><br>**Constraints**: *Maximum Length*: `10` | String getTaxId() | setTaxId(String taxId) |
| `TaxIdCountryCode` | `String` | Required | The country to which the tax-id belongs to.<br><br>**Constraints**: *Maximum Length*: `2` | String getTaxIdCountryCode() | setTaxIdCountryCode(String taxIdCountryCode) |

## Example (as JSON)

```json
{
  "taxId": "taxId6",
  "taxIdCountryCode": "taxIdCountryCode2"
}
```

