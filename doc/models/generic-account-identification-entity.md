
# Generic Account Identification Entity

Generic account identifier entity

*This model accepts additional fields of type unknown.*

## Structure

`GenericAccountIdentificationEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `string \| undefined` | Optional | Account identifier<br><br>**Constraints**: *Maximum Length*: `256` |
| `issuerName` | `string \| undefined` | Optional | Name of the issuer |
| `idScheme` | [`GenericAccountIdentificationEntityIdScheme \| undefined`](../../doc/models/containers/generic-account-identification-entity-id-scheme.md) | Optional | This is a container for any-of cases. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "accountId": "accountId4",
  "issuerName": "issuerName8",
  "idScheme": {
    "idCode": "idCode2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

