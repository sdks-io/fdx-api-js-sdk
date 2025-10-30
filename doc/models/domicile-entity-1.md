
# Domicile Entity 1

The country and region of the account's legal jurisdiction

*This model accepts additional fields of type unknown.*

## Structure

`DomicileEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `region` | `string \| undefined` | Optional | Country sub-division; state or province or territory<br><br>**Constraints**: *Maximum Length*: `64` |
| `country` | [`Iso3166CountryCode2 \| undefined`](../../doc/models/iso-3166-country-code-2.md) | Optional | ISO 3166 Country Code |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "region": "region6",
  "country": "NG",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

