
# Intermediary

Data Access Platform, Service Provider, or any other entity in the data sharing chain between a Data Provider to a Data Recipient. Properties in this structure use 'snake_case' names to match the properties in [IETF RFC 7591](https://datatracker.ietf.org/doc/rfc7591/)

*This model accepts additional fields of type unknown.*

## Structure

`Intermediary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | Name of intermediary party |
| `description` | `string \| undefined` | Optional | A short description of the intermediary |
| `uri` | `string \| undefined` | Optional | A URL string of a web page providing information about the intermediary |
| `logoUri` | `string \| undefined` | Optional | A URL string that references a logo for this intermediary |
| `contacts` | `string[] \| undefined` | Optional | Array of strings representing ways to contact people responsible for this intermediary |
| `registryReferences` | [`RegistryReference[] \| undefined`](../../doc/models/registry-reference.md) | Optional | Registry references for this intermediary |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name4",
  "description": "description4",
  "uri": "uri8",
  "logo_uri": "logo_uri0",
  "contacts": [
    "contacts1",
    "contacts2",
    "contacts3"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

