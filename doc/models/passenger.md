
# Passenger

## Structure

`Passenger`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DateOfBirth` | `LocalDate` | Optional | The passenger's date of birth.<br><br>* Format `yyyy-MM-dd`<br>* minLength: 10<br>* maxLength: 10 | LocalDate getDateOfBirth() | setDateOfBirth(LocalDate dateOfBirth) |
| `FirstName` | `String` | Optional | The passenger's first name.<br><br>> This field is required if the airline data includes passenger details or leg details.<br><br>* Encoding: ASCII | String getFirstName() | setFirstName(String firstName) |
| `LastName` | `String` | Optional | The passenger's last name.<br><br>> This field is required if the airline data includes passenger details or leg details.<br><br>* Encoding: ASCII | String getLastName() | setLastName(String lastName) |
| `PhoneNumber` | `String` | Optional | The passenger's phone number, including country code. This is an alphanumeric field that can include the '+' and '-' signs.<br><br>* Encoding: ASCII<br>* minLength: 3 characters<br>* maxLength: 30 characters | String getPhoneNumber() | setPhoneNumber(String phoneNumber) |
| `TravellerType` | `String` | Optional | The IATA passenger type code (PTC).<br><br>* Encoding: ASCII<br>* minLength: 3 characters<br>* maxLength: 6 characters | String getTravellerType() | setTravellerType(String travellerType) |

## Example (as JSON)

```json
{
  "dateOfBirth": "2016-03-13",
  "firstName": "firstName8",
  "lastName": "lastName0",
  "phoneNumber": "phoneNumber4",
  "travellerType": "travellerType4"
}
```

