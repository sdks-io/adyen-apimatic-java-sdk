
# Terminal Reassignment Target 2

Indicates where the terminal is in the process of being reassigned to.

## Structure

`TerminalReassignmentTarget2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CompanyId` | `String` | Optional | The unique identifier of the company account to which the terminal is reassigned. | String getCompanyId() | setCompanyId(String companyId) |
| `Inventory` | `boolean` | Required | Indicates if the terminal is reassigned to the inventory of the merchant account.<br><br>- If **true**, the terminal is in the inventory of the merchant account and cannot process transactions.<br>- If **false**, the terminal is reassigned directly to the merchant account and can process transactions. | boolean getInventory() | setInventory(boolean inventory) |
| `MerchantId` | `String` | Optional | The unique identifier of the merchant account to which the terminal is reassigned. | String getMerchantId() | setMerchantId(String merchantId) |
| `StoreId` | `String` | Optional | The unique identifier of the store to which the terminal is reassigned. | String getStoreId() | setStoreId(String storeId) |

## Example (as JSON)

```json
{
  "companyId": "companyId8",
  "inventory": false,
  "merchantId": "merchantId4",
  "storeId": "storeId8"
}
```

