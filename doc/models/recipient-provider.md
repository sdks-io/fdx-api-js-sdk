
# Recipient Provider

Record of Recipient at the Provider. Properties in this structure use 'snake_case' names to match the properties in [IETF RFC 7591](https://datatracker.ietf.org/doc/rfc7591/)

*This model accepts additional fields of type unknown.*

## Structure

`RecipientProvider`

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
| `clientId` | `string` | Required | OAuth 2.0 client identifier.  Unique ID representing Data Recipient and Identity Chain combination |
| `clientSecret` | `string \| undefined` | Optional | OAuth 2.0 client secret string |
| `grantTypes` | `string[]` | Required | Array of OAuth 2.0 grants made available to the Data Recipient |
| `tokenEndpointAuthMethod` | `string` | Required | Requested Authentication method for Authorization Server |
| `registrationClientUri` | `string \| undefined` | Optional | Fully qualified URI for subsequent DCR calls (GET, PUT, DELETE) for managing the Data Recipient registration |
| `status` | `string` | Required | Status of FDX OAuth 2.0 extension |
| `registrationAccessToken` | `string \| undefined` | Optional | String containing a unique DCR access token to be used in subsequent operations to manage the Data Recipient |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "client_name": "client_name0",
  "description": "description6",
  "redirect_uris": [
    "redirect_uris9",
    "redirect_uris0"
  ],
  "logo_uri": "logo_uri2",
  "client_uri": "client_uri4",
  "contacts": [
    "contacts3",
    "contacts4"
  ],
  "scope": "scope6",
  "client_id": "client_id8",
  "grant_types": [
    "grant_types7",
    "grant_types8",
    "grant_types9"
  ],
  "token_endpoint_auth_method": "token_endpoint_auth_method8",
  "status": "status8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

