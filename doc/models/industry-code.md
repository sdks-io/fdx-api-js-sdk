
# Industry Code

Industry code and type

*This model accepts additional fields of type unknown.*

## Structure

`IndustryCode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`IndustryClassificationSystem \| undefined`](../../doc/models/industry-classification-system.md) | Optional | Code type |
| `code` | `string \| undefined` | Optional | Code value |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "type": "BICS",
  "code": "code2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

