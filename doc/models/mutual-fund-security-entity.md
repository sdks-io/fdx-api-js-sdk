
# Mutual Fund Security Entity

A mutual fund

*This model accepts additional fields of type unknown.*

## Structure

`MutualFundSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mutualFundType` | [`MutualFundType2 \| undefined`](../../doc/models/mutual-fund-type-2.md) | Optional | Mutual fund type. One of OPENEND, CLOSEEND, OTHER |
| `unitsStreet` | `number \| undefined` | Optional | Units in the FI's street name, positive quantity |
| `unitsUser` | `number \| undefined` | Optional | Units in user's name directly, positive  quantity |
| `reinvestDividends` | `boolean \| undefined` | Optional | Reinvest dividends |
| `reinvestCapitalGains` | `boolean \| undefined` | Optional | Reinvest capital gains |
| `yield` | `number \| undefined` | Optional | Current yield reported as portion of the fund's assets |
| `yieldAsOfDate` | `string \| undefined` | Optional | As-of date for yield value |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "yieldAsOfDate": "2021-07-15",
  "securityCategory": "Mutual Fund Security entity",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "mutualFundType": "OTHER",
  "unitsStreet": 19.58,
  "unitsUser": 190.5,
  "reinvestDividends": false,
  "reinvestCapitalGains": false
}
```

