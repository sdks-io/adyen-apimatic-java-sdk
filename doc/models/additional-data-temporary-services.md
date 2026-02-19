
# Additional Data Temporary Services

## Structure

`AdditionalDataTemporaryServices`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EnhancedSchemeDataCustomerReference` | `String` | Optional | The customer code, if supplied by a customer.<br><br>* Encoding: ASCII<br>* maxLength: 25 | String getEnhancedSchemeDataCustomerReference() | setEnhancedSchemeDataCustomerReference(String enhancedSchemeDataCustomerReference) |
| `EnhancedSchemeDataEmployeeName` | `String` | Optional | The name or ID of the person working in a temporary capacity.<br><br>* maxLength: 40.<br>* Must not be all spaces.<br>  *Must not be all zeros. | String getEnhancedSchemeDataEmployeeName() | setEnhancedSchemeDataEmployeeName(String enhancedSchemeDataEmployeeName) |
| `EnhancedSchemeDataJobDescription` | `String` | Optional | The job description of the person working in a temporary capacity.<br><br>* maxLength: 40<br>* Must not be all spaces.<br>  *Must not be all zeros. | String getEnhancedSchemeDataJobDescription() | setEnhancedSchemeDataJobDescription(String enhancedSchemeDataJobDescription) |
| `EnhancedSchemeDataRegularHoursRate` | `String` | Optional | The amount paid for regular hours worked, [minor units](https://docs.adyen.com/development-resources/currency-codes).<br><br>* maxLength: 7<br>* Must not be empty<br>* Can be all zeros | String getEnhancedSchemeDataRegularHoursRate() | setEnhancedSchemeDataRegularHoursRate(String enhancedSchemeDataRegularHoursRate) |
| `EnhancedSchemeDataRegularHoursWorked` | `String` | Optional | The hours worked.<br><br>* maxLength: 7<br>* Must not be empty<br>* Can be all zeros | String getEnhancedSchemeDataRegularHoursWorked() | setEnhancedSchemeDataRegularHoursWorked(String enhancedSchemeDataRegularHoursWorked) |
| `EnhancedSchemeDataRequestName` | `String` | Optional | The name of the person requesting temporary services.<br><br>* maxLength: 40<br>* Must not be all zeros<br>* Must not be all spaces | String getEnhancedSchemeDataRequestName() | setEnhancedSchemeDataRequestName(String enhancedSchemeDataRequestName) |
| `EnhancedSchemeDataTempStartDate` | `String` | Optional | The billing period start date.<br><br>* Format: ddMMyy<br>* maxLength: 6 | String getEnhancedSchemeDataTempStartDate() | setEnhancedSchemeDataTempStartDate(String enhancedSchemeDataTempStartDate) |
| `EnhancedSchemeDataTempWeekEnding` | `String` | Optional | The billing period end date.<br><br>* Format: ddMMyy<br>* maxLength: 6 | String getEnhancedSchemeDataTempWeekEnding() | setEnhancedSchemeDataTempWeekEnding(String enhancedSchemeDataTempWeekEnding) |
| `EnhancedSchemeDataTotalTaxAmount` | `String` | Optional | The total tax amount, in [minor units](https://docs.adyen.com/development-resources/currency-codes). For example, 2000 means USD 20.00<br><br>* maxLength: 12 | String getEnhancedSchemeDataTotalTaxAmount() | setEnhancedSchemeDataTotalTaxAmount(String enhancedSchemeDataTotalTaxAmount) |

## Example (as JSON)

```json
{
  "enhancedSchemeData.customerReference": "enhancedSchemeData.customerReference4",
  "enhancedSchemeData.employeeName": "enhancedSchemeData.employeeName4",
  "enhancedSchemeData.jobDescription": "enhancedSchemeData.jobDescription4",
  "enhancedSchemeData.regularHoursRate": "enhancedSchemeData.regularHoursRate8",
  "enhancedSchemeData.regularHoursWorked": "enhancedSchemeData.regularHoursWorked8"
}
```

