
# Other Security Entity

Any other kind of security

*This model accepts additional fields of type unknown.*

## Structure

`OtherSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `typeDescription` | `string \| undefined` | Optional | Description of other security |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "securityCategory": "Other Security entity",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "typeDescription": "typeDescription0"
}
```

