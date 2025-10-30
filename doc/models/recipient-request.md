
# Recipient Request

Used to request a recipient registration. Properties in this structure use 'snake_case' names to match the properties in [IETF RFC 7591](https://datatracker.ietf.org/doc/rfc7591/)

*This model accepts additional fields of type unknown.*

## Structure

`RecipientRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientName` | `string` | Required | The Data Recipient or Data Recipient Application name displayed by Data Provider during the consent Flow as well as in the Consent Dashboard<br><br>**Constraints**: *Maximum Length*: `256` |
| `description` | `string \| undefined` | Optional | A short description of the Data Recipient application |
| `redirectUris` | `string[]` | Required | An array of eligible Redirect URI targets |
| `logoUri` | `string \| undefined` | Optional | Data Recipient Logo URL location |
| `clientUri` | `string \| undefined` | Optional | The URI which provides additional information about the Data Recipient |
| `contacts` | `string[] \| undefined` | Optional | Array of strings representing ways to contact individuals responsible for the Data Recipient application |
| `scope` | `string \| undefined` | Optional | String form field with a list of data clusters |
| `durationType` | [`ConsentDurationType[] \| undefined`](../../doc/models/consent-duration-type.md) | Optional | The duration of consent for the Data Recipient consumers |
| `durationPeriod` | `number \| undefined` | Optional | The maximum consent duration in days for duration_type TIME_BOUND for the Data Recipient, effective from the date of consent |
| `lookbackPeriod` | `number \| undefined` | Optional | The maximum number of days allowed for Data Recipient to obtain in transaction history, effective from the current date |
| `registryReferences` | [`RegistryReference[] \| undefined`](../../doc/models/registry-reference.md) | Optional | An array of external registries containing registered entity name, registered entity id and registry fields for the registries where the data recipient is registered |
| `intermediaries` | [`Intermediary[] \| undefined`](../../doc/models/intermediary.md) | Optional | An array of the intermediaries for this data recipient |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "client_name": "client_name6",
  "description": "description0",
  "redirect_uris": [
    "redirect_uris3",
    "redirect_uris4",
    "redirect_uris5"
  ],
  "logo_uri": "logo_uri6",
  "client_uri": "client_uri8",
  "contacts": [
    "contacts7",
    "contacts8",
    "contacts9"
  ],
  "scope": "scope2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

