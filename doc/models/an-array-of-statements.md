
# An Array of Statements

A paginated array of account statements

*This model accepts additional fields of type unknown.*

## Structure

`AnArrayOfStatements`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`PageMetadata \| undefined`](../../doc/models/page-metadata.md) | Optional | Offset IDs for navigating result sets |
| `links` | [`PageMetadataLinks \| undefined`](../../doc/models/page-metadata-links.md) | Optional | Resource URLs for navigating result sets |
| `statements` | [`StatementEntity[] \| undefined`](../../doc/models/statement-entity.md) | Optional | An array of Statement, each with its HATEOAS link to retrieve the account statement |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "page": {
    "nextOffset": "nextOffset4",
    "prevOffset": "prevOffset0",
    "totalElements": 88,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "links": {
    "next": {
      "href": "href4",
      "action": "DELETE",
      "rel": "rel8",
      "types": [
        "image/png"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "prev": {
      "href": "href8",
      "action": "GET",
      "rel": "rel2",
      "types": [
        "image/tiff"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "statements": [
    {
      "accountId": "accountId8",
      "statementId": "statementId8",
      "statementDate": "2016-03-13T12:52:32.123Z",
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
    },
    {
      "accountId": "accountId8",
      "statementId": "statementId8",
      "statementDate": "2016-03-13T12:52:32.123Z",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

