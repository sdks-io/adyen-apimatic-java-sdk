
# External Platform 2

Third-party developed platform used to initiate payment requests. For example, Magento, Zuora, etc.

## Structure

`ExternalPlatform2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Integrator` | `String` | Optional | External platform integrator. | String getIntegrator() | setIntegrator(String integrator) |
| `Name` | `String` | Optional | Name of the field. For example, Name of External Platform. | String getName() | setName(String name) |
| `Version` | `String` | Optional | Version of the field. For example, Version of External Platform. | String getVersion() | setVersion(String version) |

## Example (as JSON)

```json
{
  "integrator": "integrator4",
  "name": "name8",
  "version": "version4"
}
```

