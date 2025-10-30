
# Payment Initiation Party Method Create Response Entity

Registration between a payment initiation party and a Payment Method

*This model accepts additional fields of type unknown.*

## Structure

`PaymentInitiationPartyMethodCreateResponseEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `registrationId` | `string \| undefined` | Optional | Registration identifier between a payment initiation party and a payment method<br><br>**Constraints**: *Maximum Length*: `256` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "registrationId": "registrationId4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

