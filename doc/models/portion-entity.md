
# Portion Entity

An asset allocation with class and percentage

*This model accepts additional fields of type unknown.*

## Structure

`PortionEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assetClass` | [`AssetClass2 \| undefined`](../../doc/models/asset-class-2.md) | Optional | The asset class for this allocation |
| `percent` | `number \| undefined` | Optional | The percentage of this allocation |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "assetClass": "MONEYMARKET",
  "percent": 142.7,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

