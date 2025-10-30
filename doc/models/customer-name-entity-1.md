
# Customer Name Entity 1

The name of an individual in their role as a customer

*This model accepts additional fields of type unknown.*

## Structure

`CustomerNameEntity1`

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
  "first": "first4",
  "middle": "middle4",
  "last": "last2",
  "suffix": "suffix2",
  "prefix": "prefix6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

