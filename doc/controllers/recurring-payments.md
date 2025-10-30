# Recurring Payments

```ts
const recurringPaymentsController = new RecurringPaymentsController(client);
```

## Class Name

`RecurringPaymentsController`

## Methods

* [Search for Recurring Payments](../../doc/controllers/recurring-payments.md#search-for-recurring-payments)
* [Schedule Recurring Payment](../../doc/controllers/recurring-payments.md#schedule-recurring-payment)
* [Get Recurring Payment](../../doc/controllers/recurring-payments.md#get-recurring-payment)
* [Update Recurring Payment](../../doc/controllers/recurring-payments.md#update-recurring-payment)
* [Cancel Recurring Payment](../../doc/controllers/recurring-payments.md#cancel-recurring-payment)
* [Get Payments for Recurring Payment](../../doc/controllers/recurring-payments.md#get-payments-for-recurring-payment)


# Search for Recurring Payments

Search for recurring payments

```ts
async searchForRecurringPayments(
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  updatedSince?: string,
  offset?: string,
  limit?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RecurringPaymentsEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `updatedSince` | `string \| undefined` | Query, Optional | Return items that have been created or updated since the nextUpdateId<br><br>**Constraints**: *Maximum Length*: `256` |
| `offset` | `string \| undefined` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `limit` | `number \| undefined` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RecurringPaymentsEntity`](../../doc/models/recurring-payments-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await recurringPaymentsController.searchForRecurringPayments(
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

## Example Response *(as JSON)*

```json
{
  "page": {
    "nextOffset": "next-offset-123-xyz",
    "prevOffset": "prev-offset-456-abc",
    "totalElements": 100
  },
  "updates": {
    "nextUpdateId": "next-update-id-456-krl"
  },
  "links": {
    "next": {
      "href": "/recurring-payments?offset=next-offset-123-xyz"
    },
    "prev": {
      "href": "/recurring-payments?offset=prev-offset-456-abc"
    },
    "updates": {
      "href": "/recurring-payments?updatedSince=next-update-id-456-krl"
    }
  },
  "recurringPayments": [
    {
      "frequency": "MONTHLY",
      "duration": {
        "type": "NUMBEROFTIMES",
        "numberOfTimes": 12
      },
      "fromAccountId": "ACCOUNT-123",
      "toPayeeId": "PAYEE-ABC",
      "amount": 10.99,
      "merchantAccountId": "MERCHANT-ACCOUNT-ID-0001",
      "dueDate": "2021-08-17",
      "recurringPaymentId": "RECURRING-PAYMENT-485",
      "cancelledTimestamp": "2021-03-14T13:29:19+0000",
      "status": "CANCELLED"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Data not found for request parameters | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Schedule Recurring Payment

Schedule a recurring payment

```ts
async scheduleRecurringPayment(
  xFapiInteractionId: string,
  idempotencyKey: string,
  fdxApiActorType?: FdxApiActorType,
  body?: RecurringPaymentForUpdateEntity1,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RecurringPaymentEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `idempotencyKey` | `string` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`RecurringPaymentForUpdateEntity1 \| undefined`](../../doc/models/recurring-payment-for-update-entity-1.md) | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RecurringPaymentEntity`](../../doc/models/recurring-payment-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const idempotencyKey = 'idempotency-key4';

const body: RecurringPaymentForUpdateEntity1 = {
  frequency: RecurringPaymentFrequency2.Monthly,
  fromAccountId: 'ACCOUNT-123',
  toPayeeId: 'PAYEE-ABC',
  amount: 10.99,
  dueDate: '2021-08-17',
  duration: {
    type: RecurringPaymentDurationType2.Numberoftimes,
    numberOfTimes: 12,
  },
  merchantAccountId: 'MERCHANT-ACCOUNT-ID-0001',
};

try {
  const { result, ...httpResponse } = await recurringPaymentsController.scheduleRecurringPayment(
    xFapiInteractionId,
    idempotencyKey,
    undefined,
    body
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

## Example Response *(as JSON)*

```json
{
  "frequency": "MONTHLY",
  "duration": {
    "type": "NUMBEROFTIMES",
    "numberOfTimes": 12
  },
  "fromAccountId": "ACCOUNT-123",
  "toPayeeId": "PAYEE-ABC",
  "amount": 10.99,
  "merchantAccountId": "MERCHANT-ACCOUNT-ID-0001",
  "dueDate": "2021-08-17",
  "recurringPaymentId": "RECURRING-PAYMENT-485",
  "status": "SCHEDULED"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Request is invalid | [`CustomError`](../../doc/models/custom-error.md) |
| 404 | Requested payment is invalid | [`CustomError`](../../doc/models/custom-error.md) |
| 409 | Duplicate Request | [`RecurringPaymentEntityError`](../../doc/models/recurring-payment-entity-error.md) |
| 422 | Account type not supported | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Get Recurring Payment

Get a recurring payment

```ts
async getRecurringPayment(
  xFapiInteractionId: string,
  recurringPaymentId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RecurringPaymentEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `recurringPaymentId` | `string` | Template, Required | Recurring Payment Identifier. Uniquely identifies a recurring payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RecurringPaymentEntity`](../../doc/models/recurring-payment-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const recurringPaymentId = 'recurringPaymentId2';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await recurringPaymentsController.getRecurringPayment(
    xFapiInteractionId,
    recurringPaymentId,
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

## Example Response *(as JSON)*

```json
{
  "frequency": "MONTHLY",
  "duration": {
    "type": "NUMBEROFTIMES",
    "numberOfTimes": 12
  },
  "fromAccountId": "ACCOUNT-123",
  "toPayeeId": "PAYEE-ABC",
  "amount": 10.99,
  "merchantAccountId": "MERCHANT-ACCOUNT-ID-0001",
  "dueDate": "2021-08-17",
  "recurringPaymentId": "RECURRING-PAYMENT-485",
  "status": "SCHEDULED"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | A recurring payment with provided ID was not found | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Update Recurring Payment

Update a recurring payment

```ts
async updateRecurringPayment(
  xFapiInteractionId: string,
  recurringPaymentId: string,
  idempotencyKey: string,
  fdxApiActorType?: FdxApiActorType,
  body?: RecurringPaymentForUpdateEntity2,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RecurringPaymentEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `recurringPaymentId` | `string` | Template, Required | Recurring Payment Identifier. Uniquely identifies a recurring payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `idempotencyKey` | `string` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`RecurringPaymentForUpdateEntity2 \| undefined`](../../doc/models/recurring-payment-for-update-entity-2.md) | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RecurringPaymentEntity`](../../doc/models/recurring-payment-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const recurringPaymentId = 'recurringPaymentId2';

const idempotencyKey = 'idempotency-key4';

const body: RecurringPaymentForUpdateEntity2 = {
  frequency: RecurringPaymentFrequency2.Monthly,
  fromAccountId: 'ACCOUNT-890',
  toPayeeId: 'PAYEE-XYZ',
  amount: 5,
  dueDate: '2021-08-30',
  duration: {
    type: RecurringPaymentDurationType2.Numberoftimes,
    numberOfTimes: 12,
  },
};

try {
  const { result, ...httpResponse } = await recurringPaymentsController.updateRecurringPayment(
    xFapiInteractionId,
    recurringPaymentId,
    idempotencyKey,
    undefined,
    body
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

## Example Response *(as JSON)*

```json
{
  "frequency": "MONTHLY",
  "duration": {
    "type": "NUMBEROFTIMES",
    "numberOfTimes": 12
  },
  "fromAccountId": "ACCOUNT-123",
  "toPayeeId": "PAYEE-ABC",
  "amount": 10.99,
  "merchantAccountId": "MERCHANT-ACCOUNT-ID-0001",
  "dueDate": "2021-08-17",
  "recurringPaymentId": "RECURRING-PAYMENT-485",
  "status": "SCHEDULED"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Request is invalid | [`CustomError`](../../doc/models/custom-error.md) |
| 404 | Requested recurring payment change is invalid | [`CustomError`](../../doc/models/custom-error.md) |
| 409 | Duplicate Request | [`RecurringPaymentEntityError`](../../doc/models/recurring-payment-entity-error.md) |
| 422 | Account type not supported | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Cancel Recurring Payment

Cancel a recurring payment

```ts
async cancelRecurringPayment(
  xFapiInteractionId: string,
  recurringPaymentId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RecurringPaymentEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `recurringPaymentId` | `string` | Template, Required | Recurring Payment Identifier. Uniquely identifies a recurring payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RecurringPaymentEntity`](../../doc/models/recurring-payment-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const recurringPaymentId = 'recurringPaymentId2';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await recurringPaymentsController.cancelRecurringPayment(
    xFapiInteractionId,
    recurringPaymentId,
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

## Example Response *(as JSON)*

```json
{
  "frequency": "MONTHLY",
  "duration": {
    "type": "NUMBEROFTIMES",
    "numberOfTimes": 12
  },
  "fromAccountId": "ACCOUNT-123",
  "toPayeeId": "PAYEE-ABC",
  "amount": 10.99,
  "merchantAccountId": "MERCHANT-ACCOUNT-ID-0001",
  "dueDate": "2021-08-17",
  "recurringPaymentId": "RECURRING-PAYMENT-485",
  "cancelledTimestamp": "2021-03-14T13:29:19+0000",
  "status": "CANCELLED"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Recurring payment cannot be modified or cancelled at this time. Likely due to the state that it is in | [`CustomError`](../../doc/models/custom-error.md) |
| 404 | A recurring payment with provided ID was not found | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Get Payments for Recurring Payment

Search for payments associated with the recurring payment

```ts
async getPaymentsForRecurringPayment(
  xFapiInteractionId: string,
  recurringPaymentId: string,
  fdxApiActorType?: FdxApiActorType,
  updatedSince?: string,
  offset?: string,
  limit?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaymentsEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `recurringPaymentId` | `string` | Template, Required | Recurring Payment Identifier. Uniquely identifies a recurring payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `updatedSince` | `string \| undefined` | Query, Optional | Return items that have been created or updated since the nextUpdateId<br><br>**Constraints**: *Maximum Length*: `256` |
| `offset` | `string \| undefined` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `limit` | `number \| undefined` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaymentsEntity`](../../doc/models/payments-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const recurringPaymentId = 'recurringPaymentId2';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await recurringPaymentsController.getPaymentsForRecurringPayment(
    xFapiInteractionId,
    recurringPaymentId,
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

## Example Response *(as JSON)*

```json
{
  "page": {
    "nextOffset": "next-offset-123-xyz",
    "prevOffset": "prev-offset-456-abc",
    "totalElements": 100
  },
  "updates": {
    "nextUpdateId": "next-update-id-456-krl"
  },
  "links": {
    "next": {
      "href": "/recurring-payment/RECURRING-PAYMENT-485/payments?offset=next-offset-123-xyz"
    },
    "prev": {
      "href": "/recurring-payment/RECURRING-PAYMENT-485/payments?offset=prev-offset-456-abc"
    },
    "updates": {
      "href": "/recurring-payment/RECURRING-PAYMENT-485/payments?updatedSince=next-update-id-456-krl"
    }
  },
  "payments": [
    {
      "fromAccountId": "ACCOUNT-123",
      "toPayeeId": "PAYEE-ABC",
      "amount": 10.99,
      "merchantAccountId": "MERCHANT-ACCOUNT-ID-0001",
      "dueDate": "2021-08-17",
      "paymentId": "PAYMENT-213",
      "recurringPaymentId": "RECURRING-PAYMENT-485",
      "processedTimestamp": "2021-03-15T13:29:19+0000",
      "startedProcessingTimestamp": "2021-03-14T13:29:19+0000",
      "status": "PROCESSED",
      "links": [
        {
          "href": "/recurring-payment/RECURRING-PAYMENT-458",
          "rel": "recurringPayment"
        }
      ]
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | A recurring payment with provided ID was not found | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |

