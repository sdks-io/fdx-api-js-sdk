
# Updates Metadata Entity 2

Update IDs for retrieving updates since query

*This model accepts additional fields of type unknown.*

## Structure

`UpdatesMetadataEntity2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `nextUpdateId` | `string \| undefined` | Optional | Opaque identifier. Does not need to be numeric or have any specific pattern. Implementation specific<br><br>**Constraints**: *Maximum Length*: `256` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "nextUpdateId": "nextUpdateId4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

