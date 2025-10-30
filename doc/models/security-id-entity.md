
# Security Id Entity

Unique identifier for a security

*This model accepts additional fields of type unknown.*

## Structure

`SecurityIdEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | Security identifier<br><br>**Constraints**: *Maximum Length*: `256` |
| `idType` | [`SecurityIdType1 \| undefined`](../../doc/models/security-id-type-1.md) | Optional | CINS, CMC, CME, CUSIP, ISIN, ITSA, NASDAQ, SEDOL, SICC, VALOR, WKN |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "idType": "CMC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

