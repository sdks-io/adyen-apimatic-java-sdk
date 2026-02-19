
# Airline 1

[Airline enhanced scheme data](https://docs.adyen.com/payment-methods/cards/enhanced-scheme-data/airline/) that may be required for processing the transaction and/or for interchange savings.

## Structure

`Airline1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Agency` | [`Agency`](../../doc/models/agency.md) | Optional | - | Agency getAgency() | setAgency(Agency agency) |
| `BoardingFee` | `Long` | Optional | The amount charged for boarding the plane, in [minor units](https://docs.adyen.com/development-resources/currency-codes).<br><br>* Encoding: Numeric<br>* minLength: 1 character<br>* maxLength: 11 characters | Long getBoardingFee() | setBoardingFee(Long boardingFee) |
| `Code` | `String` | Optional | The [IATA](https://www.iata.org/services/pages/codes.aspx) 3-digit accounting code (PAX) that identifies the carrier.<br><br>* Format: IATA 3-digit accounting code (PAX)<br>* Example: KLM = 074<br>* minLength: 3 characters<br>* maxLength: 3 characters<br>* Must not start with a space or be all spaces.<br>* Must not be all zeros. | String getCode() | setCode(String code) |
| `ComputerizedReservationSystem` | `String` | Optional | The [CRS](https://en.wikipedia.org/wiki/Computer_reservation_system) used to make the reservation and purchase the ticket.<br><br>* Encoding: ASCII<br>* minLength: 4 characters<br>* maxLength: 4 characters | String getComputerizedReservationSystem() | setComputerizedReservationSystem(String computerizedReservationSystem) |
| `CustomerReferenceNumber` | `String` | Optional | The alphanumeric customer reference number.<br><br>* Encoding: ASCII<br>* maxLength: 20 characters<br>* If you send more than 20 characters, the customer reference number is truncated<br>* Must not start with a space or be all spaces. | String getCustomerReferenceNumber() | setCustomerReferenceNumber(String customerReferenceNumber) |
| `DesignatorCode` | `String` | Optional | The [IATA](https://www.iata.org/services/pages/codes.aspx) 2-letter accounting code (PAX) that identifies the carrier.<br><br>* Encoding: ASCII<br>* Example: KLM = KL<br>* minLength: 2 characters<br>* maxLength: 2 characters<br>* Must not start with a space or be all spaces. | String getDesignatorCode() | setDesignatorCode(String designatorCode) |
| `DocumentType` | `String` | Optional | A code that identifies the type of item bought. The description of the code can appear on credit card statements.<br><br>* Encoding: ASCII<br>* Example: Passenger ticket = 01<br>* minLength: 2 characters<br>* maxLength: 2 characters | String getDocumentType() | setDocumentType(String documentType) |
| `FlightDate` | `LocalDateTime` | Optional | The flight departure date. Time is optional.<br><br>* Format for date only: `yyyy-MM-dd`<br>* Format for date and time: `yyyy-MM-ddTHH:mm`<br>* Use local time of departure airport.<br>* minLength: 10 characters<br>* maxLength: 16 characters | LocalDateTime getFlightDate() | setFlightDate(LocalDateTime flightDate) |
| `Legs` | [`List<Leg>`](../../doc/models/leg.md) | Optional | - | List<Leg> getLegs() | setLegs(List<Leg> legs) |
| `PassengerName` | `String` | Required | The passenger's name, initials, and title.<br><br>* Format: last name + first name or initials + title<br>* Example: *FLYER / MARY MS*<br>* minLength: 1 character<br>* maxLength: 20 characters<br>* If you send more than 20 characters, the name is truncated<br>* Must not start with a space or be all spaces.<br>* Must not be all zeros. | String getPassengerName() | setPassengerName(String passengerName) |
| `Passengers` | [`List<Passenger>`](../../doc/models/passenger.md) | Optional | - | List<Passenger> getPassengers() | setPassengers(List<Passenger> passengers) |
| `Ticket` | [`Ticket`](../../doc/models/ticket.md) | Optional | - | Ticket getTicket() | setTicket(Ticket ticket) |
| `TravelAgency` | [`TravelAgency`](../../doc/models/travel-agency.md) | Optional | - | TravelAgency getTravelAgency() | setTravelAgency(TravelAgency travelAgency) |

## Example (as JSON)

```json
{
  "agency": {
    "invoiceNumber": "invoiceNumber6",
    "planName": "planName6"
  },
  "boardingFee": 176,
  "code": "code4",
  "computerizedReservationSystem": "computerizedReservationSystem0",
  "customerReferenceNumber": "customerReferenceNumber2",
  "passengerName": "passengerName6"
}
```

