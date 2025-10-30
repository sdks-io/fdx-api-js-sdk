
# Notifications Entity

A paginated array of Notifications

*This model accepts additional fields of type unknown.*

## Structure

`NotificationsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`PageMetadata \| undefined`](../../doc/models/page-metadata.md) | Optional | Offset IDs for navigating result sets |
| `links` | [`PageMetadataLinks \| undefined`](../../doc/models/page-metadata-links.md) | Optional | Resource URLs for navigating result sets |
| `notifications` | [`NotificationEntity[] \| undefined`](../../doc/models/notification-entity.md) | Optional | An array of Notifications |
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
  "notifications": [
    {
      "notificationId": "notificationId8",
      "type": "CONSENT_UPDATED",
      "sentOn": "2016-03-13T12:52:32.123Z",
      "category": "CONSENT",
      "severity": "WARNING",
      "priority": "MEDIUM",
      "publisher": {
        "name": "name2",
        "type": "DATA_ACCESS_PLATFORM",
        "homeUri": "homeUri6",
        "logoUri": "logoUri0",
        "registry": "ICANN",
        "registeredEntityName": "registeredEntityName0",
        "registeredEntityId": "registeredEntityId8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "subscriber": {
        "name": "name0",
        "type": "DATA_ACCESS_PLATFORM",
        "homeUri": "homeUri4",
        "logoUri": "logoUri8",
        "registry": "FDX",
        "registeredEntityName": "registeredEntityName8",
        "registeredEntityId": "registeredEntityId0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "notificationPayload": {
        "id": "id0",
        "idType": "PARTY",
        "customFields": {
          "name": "name0",
          "value": "value2",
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
      "url": {
        "href": "href6",
        "action": "POST",
        "rel": "rel0",
        "types": [
          "image/png",
          "image/tiff",
          "application/json"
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
    {
      "notificationId": "notificationId8",
      "type": "CONSENT_UPDATED",
      "sentOn": "2016-03-13T12:52:32.123Z",
      "category": "CONSENT",
      "severity": "WARNING",
      "priority": "MEDIUM",
      "publisher": {
        "name": "name2",
        "type": "DATA_ACCESS_PLATFORM",
        "homeUri": "homeUri6",
        "logoUri": "logoUri0",
        "registry": "ICANN",
        "registeredEntityName": "registeredEntityName0",
        "registeredEntityId": "registeredEntityId8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "subscriber": {
        "name": "name0",
        "type": "DATA_ACCESS_PLATFORM",
        "homeUri": "homeUri4",
        "logoUri": "logoUri8",
        "registry": "FDX",
        "registeredEntityName": "registeredEntityName8",
        "registeredEntityId": "registeredEntityId0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "notificationPayload": {
        "id": "id0",
        "idType": "PARTY",
        "customFields": {
          "name": "name0",
          "value": "value2",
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
      "url": {
        "href": "href6",
        "action": "POST",
        "rel": "rel0",
        "types": [
          "image/png",
          "image/tiff",
          "application/json"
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

