
# Additional Data Car Rental

## Structure

`AdditionalDataCarRental`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CarRentalCheckOutDate` | `String` | Optional | The pick-up date.<br><br>* Date format: `yyyyMMdd` | String getCarRentalCheckOutDate() | setCarRentalCheckOutDate(String carRentalCheckOutDate) |
| `CarRentalCustomerServiceTollFreeNumber` | `String` | Optional | The customer service phone number of the car rental company.<br><br>* Format: Alphanumeric<br>* maxLength: 17<br>* For US and CA numbers must be 10 characters in length<br>* Must not start with a space<br>* Must not contain any special characters such as + or -<br>  *Must not be all zeros. | String getCarRentalCustomerServiceTollFreeNumber() | setCarRentalCustomerServiceTollFreeNumber(String carRentalCustomerServiceTollFreeNumber) |
| `CarRentalDaysRented` | `String` | Optional | Number of days for which the car is being rented.<br><br>* Format: Numeric<br>* maxLength: 4<br>* Must not be all spaces | String getCarRentalDaysRented() | setCarRentalDaysRented(String carRentalDaysRented) |
| `CarRentalFuelCharges` | `String` | Optional | Any fuel charges associated with the rental, in [minor units](https://docs.adyen.com/development-resources/currency-codes).<br><br>* Format: Numeric<br>* maxLength: 12 | String getCarRentalFuelCharges() | setCarRentalFuelCharges(String carRentalFuelCharges) |
| `CarRentalInsuranceCharges` | `String` | Optional | Any insurance charges associated with the rental, in [minor units](https://docs.adyen.com/development-resources/currency-codes).<br><br>* Format: Numeric<br>* maxLength: 12<br>* Must not be all spaces<br>  *Must not be all zeros. | String getCarRentalInsuranceCharges() | setCarRentalInsuranceCharges(String carRentalInsuranceCharges) |
| `CarRentalLocationCity` | `String` | Optional | The city where the car is rented.<br><br>* Format: Alphanumeric<br>* maxLength: 18<br>* Must not start with a space or be all spaces<br>  *Must not be all zeros. | String getCarRentalLocationCity() | setCarRentalLocationCity(String carRentalLocationCity) |
| `CarRentalLocationCountry` | `String` | Optional | The country where the car is rented, in [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) format.<br><br>* Format: Alphanumeric<br>* maxLength: 2 | String getCarRentalLocationCountry() | setCarRentalLocationCountry(String carRentalLocationCountry) |
| `CarRentalLocationStateProvince` | `String` | Optional | The state or province where the car is rented.<br><br>* Format: Alphanumeric<br>* maxLength: 2<br>* Must not start with a space or be all spaces<br>  *Must not be all zeros. | String getCarRentalLocationStateProvince() | setCarRentalLocationStateProvince(String carRentalLocationStateProvince) |
| `CarRentalNoShowIndicator` | `String` | Optional | Indicates if the customer didn't pick up their rental car.<br><br>* Y - Customer did not pick up their car<br>* N - Not applicable | String getCarRentalNoShowIndicator() | setCarRentalNoShowIndicator(String carRentalNoShowIndicator) |
| `CarRentalOneWayDropOffCharges` | `String` | Optional | The charge for not returning a car to the original rental location, in [minor units](https://docs.adyen.com/development-resources/currency-codes).<br><br>* maxLength: 12 | String getCarRentalOneWayDropOffCharges() | setCarRentalOneWayDropOffCharges(String carRentalOneWayDropOffCharges) |
| `CarRentalRate` | `String` | Optional | The daily rental rate, in [minor units](https://docs.adyen.com/development-resources/currency-codes).<br><br>* Format: Alphanumeric<br>* maxLength: 12 | String getCarRentalRate() | setCarRentalRate(String carRentalRate) |
| `CarRentalRateIndicator` | `String` | Optional | Specifies whether the given rate is applied daily or weekly.<br><br>* D - Daily rate<br>* W - Weekly rate | String getCarRentalRateIndicator() | setCarRentalRateIndicator(String carRentalRateIndicator) |
| `CarRentalRentalAgreementNumber` | `String` | Optional | The rental agreement number for the car rental.<br><br>* Format: Alphanumeric<br>* maxLength: 9<br>* Must not start with a space or be all spaces<br>  *Must not be all zeros. | String getCarRentalRentalAgreementNumber() | setCarRentalRentalAgreementNumber(String carRentalRentalAgreementNumber) |
| `CarRentalRentalClassId` | `String` | Optional | The classification of the rental car.<br><br>* Format: Alphanumeric<br>* maxLength: 4<br>* Must not start with a space or be all spaces<br>  *Must not be all zeros. | String getCarRentalRentalClassId() | setCarRentalRentalClassId(String carRentalRentalClassId) |
| `CarRentalRenterName` | `String` | Optional | The name of the person renting the car.<br><br>* Format: Alphanumeric<br>* maxLength: 26<br>* If you send more than 26 characters, the name is truncated<br>* Must not start with a space or be all spaces<br>  *Must not be all zeros. | String getCarRentalRenterName() | setCarRentalRenterName(String carRentalRenterName) |
| `CarRentalReturnCity` | `String` | Optional | The city where the car must be returned.<br><br>* Format: Alphanumeric<br>* maxLength: 18<br>* Must not start with a space or be all spaces<br>  *Must not be all zeros. | String getCarRentalReturnCity() | setCarRentalReturnCity(String carRentalReturnCity) |
| `CarRentalReturnCountry` | `String` | Optional | The country where the car must be returned, in [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) format.<br><br>* Format: Alphanumeric<br>* maxLength: 2 | String getCarRentalReturnCountry() | setCarRentalReturnCountry(String carRentalReturnCountry) |
| `CarRentalReturnDate` | `String` | Optional | The last date to return the car by.<br><br>* Date format: `yyyyMMdd`<br>* maxLength: 8 | String getCarRentalReturnDate() | setCarRentalReturnDate(String carRentalReturnDate) |
| `CarRentalReturnLocationId` | `String` | Optional | The agency code, phone number, or address abbreviation<br><br>* Format: Alphanumeric<br>* maxLength: 10<br>* Must not start with a space or be all spaces<br>  *Must not be all zeros. | String getCarRentalReturnLocationId() | setCarRentalReturnLocationId(String carRentalReturnLocationId) |
| `CarRentalReturnStateProvince` | `String` | Optional | The state or province where the car must be returned.<br><br>* Format: Alphanumeric<br>* maxLength: 3<br>* Must not start with a space or be all spaces<br>  *Must not be all zeros. | String getCarRentalReturnStateProvince() | setCarRentalReturnStateProvince(String carRentalReturnStateProvince) |
| `CarRentalTaxExemptIndicator` | `String` | Optional | Indicates if the goods or services were tax-exempt, or if tax was not paid on them.<br><br>Values:<br><br>* Y - Goods or services were tax exempt<br>* N - Tax was not collected | String getCarRentalTaxExemptIndicator() | setCarRentalTaxExemptIndicator(String carRentalTaxExemptIndicator) |
| `TravelEntertainmentAuthDataDuration` | `String` | Optional | Number of days the car is rented for. This should be included in the auth message.<br><br>* Format: Numeric<br>* maxLength: 4 | String getTravelEntertainmentAuthDataDuration() | setTravelEntertainmentAuthDataDuration(String travelEntertainmentAuthDataDuration) |
| `TravelEntertainmentAuthDataMarket` | `String` | Optional | Indicates what market-specific dataset will be submitted or is being submitted. Value should be 'A' for car rental. This should be included in the auth message.<br><br>* Format: Alphanumeric<br>* maxLength: 1 | String getTravelEntertainmentAuthDataMarket() | setTravelEntertainmentAuthDataMarket(String travelEntertainmentAuthDataMarket) |

## Example (as JSON)

```json
{
  "carRental.checkOutDate": "carRental.checkOutDate4",
  "carRental.customerServiceTollFreeNumber": "carRental.customerServiceTollFreeNumber6",
  "carRental.daysRented": "carRental.daysRented8",
  "carRental.fuelCharges": "carRental.fuelCharges6",
  "carRental.insuranceCharges": "carRental.insuranceCharges6"
}
```

