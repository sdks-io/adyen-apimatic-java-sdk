
# Key 1

The key you share with Adyen to secure local communications when using Terminal API.

## Structure

`Key1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Identifier` | `String` | Optional | The unique identifier of the shared key. | String getIdentifier() | setIdentifier(String identifier) |
| `Passphrase` | `String` | Optional | The secure passphrase to protect the shared key. Must consist of:<br><br>* At least 12 characters.<br><br>* At least 1 uppercase letter: `[A-Z]`.<br><br>* At least 1 lowercase letter: `[a-z]`.<br><br>* At least 1 digit: `[0-9]`.<br><br>* At least 1 special character. Limited to the following: `~`, `!`, `@`, `#`, `$`, `%`, `^`, `&`, `*`, `(`, `)`, `_`, `+`, `=`, `}`, `{`, `]`, `[`, `;`, `:`, `?`, `.`, `,`, `>`, `<`. | String getPassphrase() | setPassphrase(String passphrase) |
| `Version` | `Integer` | Optional | The version number of the shared key. | Integer getVersion() | setVersion(Integer version) |

## Example (as JSON)

```json
{
  "identifier": "identifier2",
  "passphrase": "passphrase0",
  "version": 64
}
```

