
# Payment Initiation Party Name Entity 1

Name entity associated with the payment initiation party

*This model accepts additional fields of type unknown.*

## Structure

`PaymentInitiationPartyNameEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `aliasName` | `string \| undefined` | Optional | Alias name |
| `detail` | [`PaymentInitiationPartyNameEntity1Detail \| undefined`](../../doc/models/containers/payment-initiation-party-name-entity-1-detail.md) | Optional | This is a container for any-of cases. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "aliasName": "aliasName8",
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

