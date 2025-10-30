
# Option Security Entity

An option

*This model accepts additional fields of type unknown.*

## Structure

`OptionSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `secured` | [`Secured2 \| undefined`](../../doc/models/secured-2.md) | Optional | How the option is secured. One of NAKED, COVERED |
| `optionType` | [`OptionType2 \| undefined`](../../doc/models/option-type-2.md) | Optional | Option type. One of PUT, CALL |
| `strikePrice` | `number \| undefined` | Optional | Strike price / Unit price |
| `expireDate` | `string \| undefined` | Optional | Expiration date of option |
| `sharesPerContract` | `number \| undefined` | Optional | Shares per contract |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "expireDate": "2021-07-15",
  "securityCategory": "Option Security entity",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  },
  "secured": "COVERED",
  "optionType": "CALL",
  "strikePrice": 190.26,
  "sharesPerContract": 151.06
}
```

