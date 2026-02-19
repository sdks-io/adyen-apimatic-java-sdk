
# Ticket

## Structure

`Ticket`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `IssueAddress` | `String` | Optional | The address of the organization that issued the ticket.<br><br>* minLength: 0 characters<br>* maxLength: 16 characters | String getIssueAddress() | setIssueAddress(String issueAddress) |
| `IssueDate` | `LocalDate` | Optional | The date that the ticket was issued to the passenger.<br><br>* minLength: 10 characters<br>* maxLength: 10 characters<br>* Format [ISO 8601](https://www.w3.org/TR/NOTE-datetime): yyyy-MM-dd | LocalDate getIssueDate() | setIssueDate(LocalDate issueDate) |
| `Number` | `String` | Optional | The ticket's unique identifier.<br><br>* minLength: 1 character<br>* maxLength: 15 characters<br>* Must not start with a space or be all spaces.<br>* Must not be all zeros. | String getNumber() | setNumber(String number) |

## Example (as JSON)

```json
{
  "issueAddress": "issueAddress4",
  "issueDate": "2016-03-13",
  "number": "number8"
}
```

