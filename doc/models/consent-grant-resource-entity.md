
# Consent Grant Resource Entity

Entity of permissioned resources

*This model accepts additional fields of type unknown.*

## Structure

`ConsentGrantResourceEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `resourceType` | [`ConsentResourceType3`](../../doc/models/consent-resource-type-3.md) | Required | Type of resource to be permissioned |
| `resourceId` | `string` | Required | Identifier of resource to be permissioned<br><br>**Constraints**: *Maximum Length*: `256` |
| `dataClusters` | [`DataCluster[]`](../../doc/models/data-cluster.md) | Required | Names of clusters of data elements permissioned<br><br>**Constraints**: *Minimum Items*: `1` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "resourceType": "DOCUMENT",
  "resourceId": "resourceId4",
  "dataClusters": [
    "BILLS"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

