
# Updates Metadata Entity

Change IDs for synchronizable result sets

*This model accepts additional fields of type unknown.*

## Structure

`UpdatesMetadataEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `nextUpdateId` | `string \| undefined` | Optional | Opaque identifier. Does not need to be numeric or have any specific pattern. Implementation specific<br><br>**Constraints**: *Maximum Length*: `256` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "nextUpdateId": "nextUpdateId2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

