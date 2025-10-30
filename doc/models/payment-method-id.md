
# Payment Method Id

FI's unique identifier for the method of payment

*This model accepts additional fields of type unknown.*

## Structure

`PaymentMethodId`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentMethodId` | `string \| undefined` | Optional | Unique identifier of the payment method |
| `externalLocalInstrument1Code` | `string \| undefined` | Optional | Unique identifier code of the payment method rail as documented<br>internally to the FI. This is aligned with ISO 20022 pain.001,<br>transaction level |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "paymentMethodId": "paymentMethodId8",
  "externalLocalInstrument1Code": "externalLocalInstrument1Code4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

