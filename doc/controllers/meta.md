# Meta

API management and metrics

```ts
const metaController = new MetaController(client);
```

## Class Name

`MetaController`

## Methods

* [Get Availability](../../doc/controllers/meta.md#get-availability)
* [Get Capability](../../doc/controllers/meta.md#get-capability)
* [Get Certification Metrics](../../doc/controllers/meta.md#get-certification-metrics)


# Get Availability

Get information about this API's availability

```ts
async getAvailability(
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  operationId?: FdxResourceOperationId,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AvailabilityListEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `operationId` | [`FdxResourceOperationId \| undefined`](../../doc/models/fdx-resource-operation-id.md) | Query, Optional | Specific operationId for which to get the metrics. Optional |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AvailabilityListEntity`](../../doc/models/availability-list-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await metaController.getAvailability(
    xFapiInteractionId,
    fdxApiActorType
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Get Capability

Get information about this API's capability

```ts
async getCapability(
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  operationId?: FdxResourceOperationId,
  fdxVersion?: FdxVersion,
  resultType?: ResultType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CapabilityEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `operationId` | [`FdxResourceOperationId \| undefined`](../../doc/models/fdx-resource-operation-id.md) | Query, Optional | Specific operationId for which to get the metrics. Optional |
| `fdxVersion` | [`FdxVersion \| undefined`](../../doc/models/fdx-version.md) | Query, Optional | Specific FDX version for which to get the capability. Optional |
| `resultType` | [`ResultType \| undefined`](../../doc/models/result-type.md) | Query, Optional | Flag to indicate if you want a lightweight array of metadata (AccountDescriptor or Tax or Operations) or full item details (Account or a Tax subclass or Availability details). If set to 'lightweight', should only return the fields associated with the metadata entity. This field is not required, defaults to lightweight<br><br>**Default**: `ResultType.Lightweight` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CapabilityEntity`](../../doc/models/capability-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const fdxApiActorType = FdxApiActorType.Batch;

const resultType = ResultType.Lightweight;

try {
  const { result, ...httpResponse } = await metaController.getCapability(
    xFapiInteractionId,
    fdxApiActorType,
    undefined,
    undefined,
    resultType
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Get Certification Metrics

Get certification performance metrics for this implementer's APIs

```ts
async getCertificationMetrics(
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  operationId?: FdxResourceOperationId,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CertificationMetricsEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `operationId` | [`FdxResourceOperationId \| undefined`](../../doc/models/fdx-resource-operation-id.md) | Query, Optional | Specific operationId for which to get the metrics. Optional |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CertificationMetricsEntity`](../../doc/models/certification-metrics-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await metaController.getCertificationMetrics(
    xFapiInteractionId,
    fdxApiActorType
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

