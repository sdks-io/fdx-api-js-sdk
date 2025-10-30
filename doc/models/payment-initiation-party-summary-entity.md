
# Payment Initiation Party Summary Entity

Summary of a payment initiation party

*This model accepts additional fields of type unknown.*

## Structure

`PaymentInitiationPartySummaryEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentInitiationPartyId` | `string \| undefined` | Optional | Unique identifier of a payment initiation party |
| `name` | [`PaymentInitiationPartyNameEntity3 \| undefined`](../../doc/models/payment-initiation-party-name-entity-3.md) | Optional | Details of the name |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "paymentInitiationPartyId": "paymentInitiationPartyId6",
  "name": {
    "aliasName": "aliasName2",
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

