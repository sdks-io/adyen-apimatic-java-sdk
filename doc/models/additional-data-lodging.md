
# Additional Data Lodging

## Structure

`AdditionalDataLodging`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `LodgingSpecialProgramCode` | `String` | Optional | A code that corresponds to the category of lodging charges for the payment. Possible values:<br><br>* 1: Lodging<br>* 2: No show reservation<br>* 3: Advanced deposit | String getLodgingSpecialProgramCode() | setLodgingSpecialProgramCode(String lodgingSpecialProgramCode) |
| `LodgingCheckInDate` | `String` | Optional | The arrival date.<br><br>* Date format: **yyyyMmDd**. For example, for 2023 April 22, **20230422**. | String getLodgingCheckInDate() | setLodgingCheckInDate(String lodgingCheckInDate) |
| `LodgingCheckOutDate` | `String` | Optional | The departure date.<br><br>* Date format: **yyyyMmDd**. For example, for 2023 April 22, **20230422**. | String getLodgingCheckOutDate() | setLodgingCheckOutDate(String lodgingCheckOutDate) |
| `LodgingCustomerServiceTollFreeNumber` | `String` | Optional | The toll-free phone number for the lodging.<br><br>* Format: numeric<br>* Max length: 17 characters.<br>* For US and CA numbers must be 10 characters in length<br>* Must not start with a space<br>* Must not contain any special characters such as + or -<br>* Must not be all zeros. | String getLodgingCustomerServiceTollFreeNumber() | setLodgingCustomerServiceTollFreeNumber(String lodgingCustomerServiceTollFreeNumber) |
| `LodgingFireSafetyActIndicator` | `String` | Optional | Identifies that the facility complies with the Hotel and Motel Fire Safety Act of 1990. Must be 'Y' or 'N'.<br><br>* Format: alphabetic<br>* Max length: 1 character | String getLodgingFireSafetyActIndicator() | setLodgingFireSafetyActIndicator(String lodgingFireSafetyActIndicator) |
| `LodgingFolioCashAdvances` | `String` | Optional | The folio cash advances, in [minor units](https://docs.adyen.com/development-resources/currency-codes).<br><br>* Format: numeric<br>* Max length: 12 characters | String getLodgingFolioCashAdvances() | setLodgingFolioCashAdvances(String lodgingFolioCashAdvances) |
| `LodgingFolioNumber` | `String` | Optional | The card acceptor’s internal invoice or billing ID reference number.<br><br>* Max length: 25 characters<br>* Must not start with a space<br>* Must not contain any special characters<br>* Must not be all zeros. | String getLodgingFolioNumber() | setLodgingFolioNumber(String lodgingFolioNumber) |
| `LodgingFoodBeverageCharges` | `String` | Optional | Any charges for food and beverages associated with the booking, in [minor units](https://docs.adyen.com/development-resources/currency-codes).<br><br>* Format: numeric<br>* Max length: 12 characters | String getLodgingFoodBeverageCharges() | setLodgingFoodBeverageCharges(String lodgingFoodBeverageCharges) |
| `LodgingNoShowIndicator` | `String` | Optional | Indicates if the customer didn't check in for their booking.<br>Possible values:<br><br>* **Y**: the customer didn't check in<br>* **N**: the customer checked in | String getLodgingNoShowIndicator() | setLodgingNoShowIndicator(String lodgingNoShowIndicator) |
| `LodgingPrepaidExpenses` | `String` | Optional | The prepaid expenses for the booking.<br><br>* Format: numeric<br>* Max length: 12 characters | String getLodgingPrepaidExpenses() | setLodgingPrepaidExpenses(String lodgingPrepaidExpenses) |
| `LodgingPropertyPhoneNumber` | `String` | Optional | The lodging property location's phone number.<br><br>* Format: numeric<br>* Min length: 10 characters<br>* Max length: 17 characters<br>* For US and CA numbers must be 10 characters in length<br>* Must not start with a space<br>* Must not contain any special characters such as + or -<br>* Must not be all zeros. | String getLodgingPropertyPhoneNumber() | setLodgingPropertyPhoneNumber(String lodgingPropertyPhoneNumber) |
| `LodgingRoom1NumberOfNights` | `String` | Optional | The total number of nights the room is booked for.<br><br>* Format: numeric<br>* Must be a number between 0 and 99<br>* Max length: 4 characters | String getLodgingRoom1NumberOfNights() | setLodgingRoom1NumberOfNights(String lodgingRoom1NumberOfNights) |
| `LodgingRoom1Rate` | `String` | Optional | The rate for the room, in [minor units](https://docs.adyen.com/development-resources/currency-codes).<br><br>* Format: numeric<br>* Max length: 12 characters<br>* Must not be a negative number | String getLodgingRoom1Rate() | setLodgingRoom1Rate(String lodgingRoom1Rate) |
| `LodgingTotalRoomTax` | `String` | Optional | The total room tax amount, in [minor units](https://docs.adyen.com/development-resources/currency-codes).<br><br>* Format: numeric<br>* Max length: 12 characters<br>* Must not be a negative number | String getLodgingTotalRoomTax() | setLodgingTotalRoomTax(String lodgingTotalRoomTax) |
| `LodgingTotalTax` | `String` | Optional | The total tax amount, in [minor units](https://docs.adyen.com/development-resources/currency-codes).<br><br>* Format: numeric<br>* Max length: 12 characters<br>* Must not be a negative number | String getLodgingTotalTax() | setLodgingTotalTax(String lodgingTotalTax) |
| `TravelEntertainmentAuthDataDuration` | `String` | Optional | The number of nights. This should be included in the auth message.<br><br>* Format: numeric<br>* Max length: 4 characters | String getTravelEntertainmentAuthDataDuration() | setTravelEntertainmentAuthDataDuration(String travelEntertainmentAuthDataDuration) |
| `TravelEntertainmentAuthDataMarket` | `String` | Optional | Indicates what market-specific dataset will be submitted. Must be 'H' for Hotel. This should be included in the auth message.<br><br>* Format: alphanumeric<br>* Max length: 1 character | String getTravelEntertainmentAuthDataMarket() | setTravelEntertainmentAuthDataMarket(String travelEntertainmentAuthDataMarket) |

## Example (as JSON)

```json
{
  "lodging.SpecialProgramCode": "lodging.SpecialProgramCode8",
  "lodging.checkInDate": "lodging.checkInDate2",
  "lodging.checkOutDate": "lodging.checkOutDate6",
  "lodging.customerServiceTollFreeNumber": "lodging.customerServiceTollFreeNumber4",
  "lodging.fireSafetyActIndicator": "lodging.fireSafetyActIndicator4"
}
```

