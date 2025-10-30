
# Direct Deposit Entity

Direct deposit details

*This model accepts additional fields of type unknown.*

## Structure

`DirectDepositEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `directDepositId` | `string \| undefined` | Optional | Unique identifier of the direct deposit configuration<br><br>**Constraints**: *Maximum Length*: `256` |
| `registrationTypeCode` | `string \| undefined` | Optional | Type code of a registration for a direct deposit account |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "directDepositId": "directDepositId2",
  "registrationTypeCode": "registrationTypeCode0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

