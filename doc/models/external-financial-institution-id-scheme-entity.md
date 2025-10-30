
# External Financial Institution Id Scheme Entity

External financial institution identification scheme

*This model accepts additional fields of type unknown.*

## Structure

`ExternalFinancialInstitutionIdSchemeEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idCode` | `string \| undefined` | Optional | Identification code<br><br>**Constraints**: *Maximum Length*: `256` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "idCode": "idCode6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

