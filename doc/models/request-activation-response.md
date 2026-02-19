
# Request Activation Response

## Structure

`RequestActivationResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CompanyId` | `String` | Optional | The unique identifier of the company account. | String getCompanyId() | setCompanyId(String companyId) |
| `MerchantId` | `String` | Optional | The unique identifier of the merchant account you requested to activate. | String getMerchantId() | setMerchantId(String merchantId) |

## Example (as JSON)

```json
{
  "companyId": "companyId6",
  "merchantId": "merchantId2"
}
```

