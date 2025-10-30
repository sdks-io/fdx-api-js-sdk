
# Customer Name Entity

The customer's name

*This model accepts additional fields of type unknown.*

## Structure

`CustomerNameEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `first` | `string \| undefined` | Optional | First name |
| `middle` | `string \| undefined` | Optional | Middle initial |
| `last` | `string \| undefined` | Optional | Last name |
| `suffix` | `string \| undefined` | Optional | Generational or academic suffix |
| `prefix` | `string \| undefined` | Optional | Name prefix, e.g. Mr. |
| `company` | `string \| undefined` | Optional | Company name |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "first": "first2",
  "middle": "middle2",
  "last": "last6",
  "suffix": "suffix6",
  "prefix": "prefix4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

