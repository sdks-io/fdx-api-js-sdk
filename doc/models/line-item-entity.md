
# Line Item Entity

A line item within a transaction

*This model accepts additional fields of type unknown.*

## Structure

`LineItemEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `string \| undefined` | Optional | The description of the line item |
| `amount` | `number \| undefined` | Optional | The amount of money attributable to this line item |
| `checkNumber` | `number \| undefined` | Optional | Check number |
| `memo` | `string \| undefined` | Optional | Secondary item description<br><br>**Constraints**: *Maximum Length*: `255` |
| `reference` | `string \| undefined` | Optional | A reference number |
| `imageIds` | `string[] \| undefined` | Optional | Array of image identifiers (unique to transaction) used to retrieve images of check or transaction receipt |
| `links` | [`HateoasLink[] \| undefined`](../../doc/models/hateoas-link.md) | Optional | Links (unique to this Transaction) used to retrieve images of checks or transaction receipts, or invoke other APIs |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "description": "description4",
  "amount": 66.76,
  "checkNumber": 104,
  "memo": "memo8",
  "reference": "reference0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

