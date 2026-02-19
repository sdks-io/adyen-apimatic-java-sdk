
# Create Merchant Request

## Structure

`CreateMerchantRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BusinessLineId` | `String` | Optional | The unique identifier of the [business line](https://docs.adyen.com/api-explorer/#/legalentity/latest/post/businessLines). Required for an Adyen for Platforms Manage integration. | String getBusinessLineId() | setBusinessLineId(String businessLineId) |
| `CompanyId` | `String` | Required | The unique identifier of the company account. | String getCompanyId() | setCompanyId(String companyId) |
| `Description` | `String` | Optional | Your description for the merchant account, maximum 300 characters.<br><br>**Constraints**: *Maximum Length*: `300` | String getDescription() | setDescription(String description) |
| `LegalEntityId` | `String` | Optional | The unique identifier of the [legal entity](https://docs.adyen.com/api-explorer/#/legalentity/latest/post/legalEntities). Required for an Adyen for Platforms Manage integration. | String getLegalEntityId() | setLegalEntityId(String legalEntityId) |
| `PricingPlan` | `String` | Optional | Sets the pricing plan for the merchant account. Required for an Adyen for Platforms Manage integration. Your Adyen contact will provide the values that you can use. | String getPricingPlan() | setPricingPlan(String pricingPlan) |
| `Reference` | `String` | Optional | Your reference for the merchant account. To make this reference the unique identifier of the merchant account, your Adyen contact can set up a template on your company account. The template can have 6 to 255 characters with upper- and lower-case letters, underscores, and numbers. When your company account has a template, then the `reference` is required and must be unique within the company account. | String getReference() | setReference(String reference) |
| `SalesChannels` | `List<String>` | Optional | List of sales channels that the merchant will process payments with | List<String> getSalesChannels() | setSalesChannels(List<String> salesChannels) |

## Example (as JSON)

```json
{
  "businessLineId": "businessLineId8",
  "companyId": "companyId6",
  "description": "description6",
  "legalEntityId": "legalEntityId2",
  "pricingPlan": "pricingPlan2",
  "reference": "reference2"
}
```

