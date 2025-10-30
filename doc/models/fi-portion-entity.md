
# Fi Portion Entity

Financial Institution-specific asset allocation

*This model accepts additional fields of type unknown.*

## Structure

`FiPortionEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assetClass` | `string \| undefined` | Optional | Financial Institution-specific asset class |
| `percent` | `number \| undefined` | Optional | Percentage of asset class that falls under this asset |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "assetClass": "assetClass0",
  "percent": 210.02,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

