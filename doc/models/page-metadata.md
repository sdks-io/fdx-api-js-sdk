
# Page Metadata

Offset IDs for navigating result sets

*This model accepts additional fields of type unknown.*

## Structure

`PageMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `nextOffset` | `string \| undefined` | Optional | Opaque identifier. Does not need to be numeric or have any specific pattern. Implementation specific |
| `prevOffset` | `string \| undefined` | Optional | Opaque identifier. Does not need to be numeric or have any specific pattern. Implementation specific |
| `totalElements` | `number \| undefined` | Optional | Total number of elements |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "nextOffset": "2",
  "prevOffset": "1",
  "totalElements": 3,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

