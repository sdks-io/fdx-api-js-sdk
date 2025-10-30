
# Payment Method System Proprietary

Proprietary identifier of the external clearing system when the payment rail is not part of the ISO 20022 scope

*This model accepts additional fields of type unknown.*

## Structure

`PaymentMethodSystemProprietary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `externalClearingSystemIdentification1Proprietary` | `string \| undefined` | Optional | For few examples where the payment rail is not part of the ISO 20022 scope |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "externalClearingSystemIdentification1Proprietary": "externalClearingSystemIdentification1Proprietary0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

