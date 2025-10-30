
# Local Tax Withholding 1

Amount of local income tax withheld, if any

*This model accepts additional fields of type unknown.*

## Structure

`LocalTaxWithholding1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `taxWithheld` | `number \| undefined` | Optional | Amount of local income tax withheld |
| `localityName` | `string \| undefined` | Optional | Locality name |
| `income` | `number \| undefined` | Optional | Income amount for local tax purposes |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "taxWithheld": 15.4,
  "localityName": "localityName2",
  "income": 207.06,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

