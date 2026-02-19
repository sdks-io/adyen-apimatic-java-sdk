
# Kiosk Mode Settings 1

Settings for kiosk mode.

## Structure

`KioskModeSettings1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AllowedAppsInKioskMode` | `List<String>` | Optional | List of package names for apps allowed to run in kiosk mode. | List<String> getAllowedAppsInKioskMode() | setAllowedAppsInKioskMode(List<String> allowedAppsInKioskMode) |
| `KioskAppOnStartup` | `String` | Optional | The package name of the app to launch on startup. This must be one of the apps included in `allowedAppsInKioskMode`. | String getKioskAppOnStartup() | setKioskAppOnStartup(String kioskAppOnStartup) |

## Example (as JSON)

```json
{
  "allowedAppsInKioskMode": [
    "allowedAppsInKioskMode2",
    "allowedAppsInKioskMode1",
    "allowedAppsInKioskMode0"
  ],
  "kioskAppOnStartup": "kioskAppOnStartup2"
}
```

