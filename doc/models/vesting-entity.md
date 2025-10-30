
# Vesting Entity

Represents the vesting of ownership of an investment account

*This model accepts additional fields of type unknown.*

## Structure

`VestingEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vestingDate` | `string \| undefined` | Optional | Vesting date |
| `symbol` | `string \| undefined` | Optional | Security symbol |
| `strikePrice` | `number \| undefined` | Optional | Strike price |
| `vestingPercentage` | `number \| undefined` | Optional | Vesting percentage |
| `otherVestAmount` | `number \| undefined` | Optional | Other vested amount |
| `otherVestPercentage` | `number \| undefined` | Optional | Other vested percentage |
| `vestedBalance` | `number \| undefined` | Optional | Vested balance |
| `unVestedBalance` | `number \| undefined` | Optional | Unvested balance |
| `vestedQuantity` | `number \| undefined` | Optional | Vested quantity |
| `unVestedQuantity` | `number \| undefined` | Optional | Unvested quantity |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "vestingDate": "2021-07-15",
  "symbol": "symbol2",
  "strikePrice": 29.46,
  "vestingPercentage": 3.96,
  "otherVestAmount": 120.96,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

