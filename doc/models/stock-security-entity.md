
# Stock Security Entity

A stock security

*This model accepts additional fields of type unknown.*

## Structure

`StockSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unitsStreet` | `number \| undefined` | Optional | The units in the FI's street name as a positive quantity |
| `unitsUser` | `number \| undefined` | Optional | The units in user's name directly as a positive quantity |
| `reinvestDividends` | `boolean \| undefined` | Optional | Selection to reinvest dividends |
| `stockType` | [`StockType2 \| undefined`](../../doc/models/stock-type-2.md) | Optional | COMMON, PREFERRED, CONVERTIBLE, OTHER |
| `yield` | `number \| undefined` | Optional | The current yield |
| `yieldAsOfDate` | `string \| undefined` | Optional | Yield as-of date |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "yieldAsOfDate": "2021-07-15",
  "securityCategory": "Stock Security entity",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "unitsStreet": 42.06,
  "unitsUser": 168.02,
  "reinvestDividends": false,
  "stockType": "COMMON",
  "yield": 135.68
}
```

