
# State Tax Withholding 2

Amount of state income tax withheld

*This model accepts additional fields of type unknown.*

## Structure

`StateTaxWithholding2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `taxWithheld` | `number \| undefined` | Optional | Amount of state income tax withheld |
| `taxId` | `string \| undefined` | Optional | Filer's state tax id |
| `income` | `number \| undefined` | Optional | Income amount for state tax purposes |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "taxWithheld": 252.7,
  "taxId": "taxId2",
  "income": 67.64,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

