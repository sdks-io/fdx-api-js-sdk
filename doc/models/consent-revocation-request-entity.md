
# Consent Revocation Request Entity

Details of request to revoke consent grant

*This model accepts additional fields of type unknown.*

## Structure

`ConsentRevocationRequestEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reason` | [`ConsentUpdateReason1 \| undefined`](../../doc/models/consent-update-reason-1.md) | Optional | The reason for consent revocation |
| `initiator` | [`PartyType2 \| undefined`](../../doc/models/party-type-2.md) | Optional | The party initiating revocation |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "reason": "BUSINESS_RULE",
  "initiator": "MERCHANT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

