
# Payment Initiation Party Name Entity 3

Details of the name

*This model accepts additional fields of type unknown.*

## Structure

`PaymentInitiationPartyNameEntity3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `aliasName` | `string \| undefined` | Optional | Alias name |
| `detail` | [`PaymentInitiationPartyNameEntity3Detail \| undefined`](../../doc/models/containers/payment-initiation-party-name-entity-3-detail.md) | Optional | This is a container for any-of cases. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "aliasName": "aliasName4",
  "detail": {
    "companyName": "companyName0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

