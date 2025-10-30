
# Basic Auth for Qr

Tax form credentials container for QR Code purposes

*This model accepts additional fields of type unknown.*

## Structure

`BasicAuthForQr`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `basicAuth` | [`BasicAuthCredentials1 \| undefined`](../../doc/models/basic-auth-credentials-1.md) | Optional | The Basic Authentication credentials to retrieve a tax form |
| `version` | [`FdxVersion \| undefined`](../../doc/models/fdx-version.md) | Optional | [Financial Data Exchange (FDX)](https://financialdataexchange.org/) schema version number (e.g. "V5.0"). |
| `softwareId` | `string \| undefined` | Optional | The FDX registration ID of company or software generating this tax data |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "basicAuth": {
    "taxYear": 2018,
    "taxFormType": "Tax1099Ltc",
    "id": "id0",
    "passcode": "passcode4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "version": "V6.1.0",
  "softwareId": "softwareId0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

