
# Page Metadata Links

Resource URLs for navigating result sets

*This model accepts additional fields of type unknown.*

## Structure

`PageMetadataLinks`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `next` | [`HateoasLink \| undefined`](../../doc/models/hateoas-link.md) | Optional | Resource URL for retrieving next dataset |
| `prev` | [`HateoasLink \| undefined`](../../doc/models/hateoas-link.md) | Optional | Resource URL for retrieving previous dataset |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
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
}
```

