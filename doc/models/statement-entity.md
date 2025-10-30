
# Statement Entity

An account statement

*This model accepts additional fields of type unknown.*

## Structure

`StatementEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `string \| undefined` | Optional | Corresponds to accountId in Account entity<br><br>**Constraints**: *Maximum Length*: `256` |
| `statementId` | `string \| undefined` | Optional | Long-term persistent identity of the statement<br><br>**Constraints**: *Maximum Length*: `256` |
| `statementDate` | `string \| undefined` | Optional | Date of the statement |
| `description` | `string \| undefined` | Optional | Description of statement |
| `links` | [`HateoasLink[] \| undefined`](../../doc/models/hateoas-link.md) | Optional | The links to retrieve this account statement, or to invoke other APIs |
| `status` | [`DocumentStatus2 \| undefined`](../../doc/models/document-status-2.md) | Optional | Availability status of statement |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "statementDate": "2021-07-15",
  "accountId": "accountId8",
  "statementId": "statementId2",
  "description": "description8",
  "links": [
    {
      "href": "href6",
      "action": "PATCH",
      "rel": "rel0",
      "types": [
        "application/json",
        "application/pdf"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "href": "href6",
      "action": "PATCH",
      "rel": "rel0",
      "types": [
        "application/json",
        "application/pdf"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

