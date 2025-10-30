
# Electronic Address Entity

Electronic address details

*This model accepts additional fields of type unknown.*

## Structure

`ElectronicAddressEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `emailAddressText` | `string \| undefined` | Optional | Value of the email address |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "emailAddressText": "emailAddressText4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

