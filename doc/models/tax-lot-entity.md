
# Tax Lot Entity

Block of securities receiving the same tax treatment

*This model accepts additional fields of type unknown.*

## Structure

`TaxLotEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `originalPurchaseDate` | `string \| undefined` | Optional | Lot acquired date |
| `quantity` | `number \| undefined` | Optional | Lot quantity |
| `purchasedPrice` | `number \| undefined` | Optional | Original purchase price |
| `costBasis` | `number \| undefined` | Optional | Total amount of money spent acquiring this lot including any fees or commission expenses incurred |
| `currentValue` | `number \| undefined` | Optional | Lot market value |
| `positionType` | [`PositionType1 \| undefined`](../../doc/models/position-type-1.md) | Optional | LONG, SHORT |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "originalPurchaseDate": "2021-07-15",
  "quantity": 125.82,
  "purchasedPrice": 164.26,
  "costBasis": 46.96,
  "currentValue": 114.92,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

