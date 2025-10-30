
# Currency Entity 1

Currency information if it is different from Account entity

*This model accepts additional fields of type unknown.*

## Structure

`CurrencyEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currencyRate` | `number \| undefined` | Optional | Currency rate between original and converted currency |
| `currencyCode` | [`Iso4217CurrencyCode \| undefined`](../../doc/models/iso-4217-currency-code.md) | Optional | ISO 4217 currency code |
| `originalCurrencyCode` | [`Iso4217CurrencyCode1 \| undefined`](../../doc/models/iso-4217-currency-code-1.md) | Optional | Original ISO 4217 currency code |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "currencyRate": 20.34,
  "currencyCode": "TND",
  "originalCurrencyCode": "KZT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

