
# Currency Entity 2

Currency if different from that of account

*This model accepts additional fields of type unknown.*

## Structure

`CurrencyEntity2`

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
  "currencyRate": 13.12,
  "currencyCode": "IDR",
  "originalCurrencyCode": "AMD",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

