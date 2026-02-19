
# Agency

## Structure

`Agency`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InvoiceNumber` | `String` | Optional | The reference number for the invoice, issued by the agency.<br><br>* Encoding: ASCII<br>* minLength: 1 character<br>* maxLength: 6 characters | String getInvoiceNumber() | setInvoiceNumber(String invoiceNumber) |
| `PlanName` | `String` | Optional | The two-letter agency plan identifier.<br><br>* Encoding: ASCII<br>* minLength: 2 characters<br>* maxLength: 2 characters | String getPlanName() | setPlanName(String planName) |

## Example (as JSON)

```json
{
  "invoiceNumber": "invoiceNumber6",
  "planName": "planName6"
}
```

