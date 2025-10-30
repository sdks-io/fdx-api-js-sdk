
# Name Address and Phone

Acquirer's information contact name, street address, city or town, state or province, country, ZIP or foreign postal code, and telephone no. (If different from ACQUIRER)

*This model accepts additional fields of type unknown.*

## Structure

`NameAddressAndPhone`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `line1` | `string \| undefined` | Optional | Address line 1<br><br>**Constraints**: *Maximum Length*: `64` |
| `line2` | `string \| undefined` | Optional | Address line 2<br><br>**Constraints**: *Maximum Length*: `64` |
| `line3` | `string \| undefined` | Optional | Address line 3<br><br>**Constraints**: *Maximum Length*: `64` |
| `city` | `string \| undefined` | Optional | City<br><br>**Constraints**: *Maximum Length*: `64` |
| `region` | `string \| undefined` | Optional | State, Province, Territory, Canton or Prefecture. From [Universal Postal Union](https://www.upu.int/en/Postal-Solutions/Programmes-Services/Addressing-Solutions#addressing-s42-standard) as of 2-26-2020, [S42 International Address Standards](https://www.upu.int/UPU/media/upu/documents/PostCode/S42_International-Addressing-Standards.pdf). For U.S. addresses can be 2-character code from '#/components/schemas/StateCode'<br><br>**Constraints**: *Maximum Length*: `64` |
| `postalCode` | `string \| undefined` | Optional | Postal code<br><br>**Constraints**: *Maximum Length*: `16` |
| `country` | [`Iso3166CountryCode \| undefined`](../../doc/models/iso-3166-country-code.md) | Optional | Country code |
| `name1` | `string \| undefined` | Optional | Name line 1<br><br>**Constraints**: *Maximum Length*: `64` |
| `name2` | `string \| undefined` | Optional | Name line 2<br><br>**Constraints**: *Maximum Length*: `64` |
| `phone` | [`TelephoneNumberPlusExtension2 \| undefined`](../../doc/models/telephone-number-plus-extension-2.md) | Optional | Phone number |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "line1": "line16",
  "line2": "line28",
  "line3": "line36",
  "city": "city4",
  "region": "region0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

