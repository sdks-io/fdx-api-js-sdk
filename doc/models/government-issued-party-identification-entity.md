
# Government Issued Party Identification Entity

Government issued identification document that is used to uniquely
identify a person or business

*This model accepts additional fields of type unknown.*

## Structure

`GovernmentIssuedPartyIdentificationEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idNumber` | `string \| undefined` | Optional | Identification number<br><br>**Constraints**: *Maximum Length*: `256` |
| `issuedDate` | `string \| undefined` | Optional | Issued date |
| `expiryDate` | `string \| undefined` | Optional | Expiry date |
| `type` | [`GovernmentIssuedIdType2 \| undefined`](../../doc/models/government-issued-id-type-2.md) | Optional | Type of the identification |
| `issuingCountryName` | `string \| undefined` | Optional | Name of the issuing country |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "idNumber": "idNumber2",
  "issuedDate": "issuedDate4",
  "expiryDate": "expiryDate4",
  "type": "DRIVERLICENSE",
  "issuingCountryName": "issuingCountryName0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

