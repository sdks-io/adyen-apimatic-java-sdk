
# Company 2

## Structure

`Company2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Links` | [`CompanyLinks2`](../../doc/models/company-links-2.md) | Optional | References to resources connected with this company. | CompanyLinks2 getLinks() | setLinks(CompanyLinks2 links) |
| `DataCenters` | [`List<DataCenter>`](../../doc/models/data-center.md) | Optional | List of available data centers.<br><br>Adyen has several data centers around the world.In the URL that you use for making API requests, we recommend you use the live URL prefix from the data center closest to your shoppers. | List<DataCenter> getDataCenters() | setDataCenters(List<DataCenter> dataCenters) |
| `Description` | `String` | Optional | Your description for the company account, maximum 300 characters | String getDescription() | setDescription(String description) |
| `Id` | `String` | Optional | The unique identifier of the company account. | String getId() | setId(String id) |
| `Name` | `String` | Optional | The legal or trading name of the company. | String getName() | setName(String name) |
| `Reference` | `String` | Optional | Your reference to the account | String getReference() | setReference(String reference) |
| `Status` | `String` | Optional | The status of the company account.<br><br>Possible values:<br><br>* **Active**: Users can log in. Processing and payout capabilities depend on the status of the merchant account.<br>* **Inactive**: Users can log in. Payment processing and payouts are disabled.<br>* **Closed**: The company account is closed and this cannot be reversed. Users cannot log in. Payment processing and payouts are disabled. | String getStatus() | setStatus(String status) |

## Example (as JSON)

```json
{
  "_links": {
    "apiCredentials": {
      "href": "href8"
    },
    "self": {
      "href": "href0"
    },
    "users": {
      "href": "href8"
    },
    "webhooks": {
      "href": "href8"
    }
  },
  "dataCenters": [
    {
      "livePrefix": "livePrefix4",
      "name": "name6"
    },
    {
      "livePrefix": "livePrefix4",
      "name": "name6"
    },
    {
      "livePrefix": "livePrefix4",
      "name": "name6"
    }
  ],
  "description": "description0",
  "id": "id0",
  "name": "name0"
}
```

