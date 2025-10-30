
# Other Monetary Amount

A monetary amount with its source name and its currency code

*This model accepts additional fields of type unknown.*

## Structure

`OtherMonetaryAmount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `number` | Required | The monetary amount |
| `currency` | [`Iso4217CurrencyCode \| undefined`](../../doc/models/iso-4217-currency-code.md) | Optional | Currency code of the monetary amount |
| `name` | `string \| undefined` | Optional | The source name of this monetary amount |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 203.16,
  "currency": "QAR",
  "name": "name4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

