
# Monetary Amount 6

Net pay for covered period

*This model accepts additional fields of type unknown.*

## Structure

`MonetaryAmount6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `number` | Required | The monetary amount |
| `currency` | [`Iso4217CurrencyCode \| undefined`](../../doc/models/iso-4217-currency-code.md) | Optional | Currency code of the monetary amount |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 202.18,
  "currency": "BOB",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

