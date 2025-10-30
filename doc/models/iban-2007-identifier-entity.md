
# Iban 2007 Identifier Entity

IBAN 2007 account identifier

*This model accepts additional fields of type unknown.*

## Structure

`Iban2007IdentifierEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `iban2007Id` | `string \| undefined` | Optional | Value of the account identifier<br><br>**Constraints**: *Maximum Length*: `256` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "iban2007Id": "iban2007Id4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

