
# Consent Requested Resource Entity

Details of requested resource and data clusters

*This model accepts additional fields of type unknown.*

## Structure

`ConsentRequestedResourceEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `resourceType` | [`ConsentResourceType1`](../../doc/models/consent-resource-type-1.md) | Required | Type of resource permission requested |
| `dataClusters` | [`DataCluster[]`](../../doc/models/data-cluster.md) | Required | Names of clusters of data elements requested<br><br>**Constraints**: *Minimum Items*: `1` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "resourceType": "CUSTOMER",
  "dataClusters": [
    "CUSTOMER_PERSONAL",
    "IMAGES",
    "INVESTMENTS"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

