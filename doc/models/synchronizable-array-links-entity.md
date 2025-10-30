
# Synchronizable Array Links Entity

Resource URLs for retrieving changes, next or previous datasets

*This model accepts additional fields of type unknown.*

## Structure

`SynchronizableArrayLinksEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `next` | [`HateoasLink \| undefined`](../../doc/models/hateoas-link.md) | Optional | Resource URL for retrieving next dataset |
| `prev` | [`HateoasLink \| undefined`](../../doc/models/hateoas-link.md) | Optional | Resource URL for retrieving previous dataset |
| `updates` | [`HateoasLink \| undefined`](../../doc/models/hateoas-link.md) | Optional | Resource URL for retrieving updates since last request |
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
  "updates": {
    "href": "href2",
    "action": "PATCH",
    "rel": "rel6",
    "types": [
      "image/jpeg"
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

