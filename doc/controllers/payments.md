# Payments

Manage payments

```ts
const paymentsController = new PaymentsController(client);
```

## Class Name

`PaymentsController`

## Methods

* [Search for Payments](../../doc/controllers/payments.md#search-for-payments)
* [Schedule Payment](../../doc/controllers/payments.md#schedule-payment)
* [Get Payment](../../doc/controllers/payments.md#get-payment)
* [Update Payment](../../doc/controllers/payments.md#update-payment)
* [Cancel Payment](../../doc/controllers/payments.md#cancel-payment)


# Search for Payments

Search for payments

```ts
async searchForPayments(
  xFapiInteractionId: string,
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

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await paymentsController.searchForPayments(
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
      "href": "/payments?offset=next-offset-123-xyz"
    },
    "prev": {
      "href": "/payments?offset=prev-offset-456-abc"
    },
    "updates": {
      "href": "/payments?updatedSince=next-update-id-456-krl"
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
          "href": "/recurring-payment/RECURRING-PAYMENT-485",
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
| 404 | Data not found for request parameters | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Schedule Payment

Schedule a payment

```ts
async schedulePayment(
  xFapiInteractionId: string,
  idempotencyKey: string,
  fdxApiActorType?: FdxApiActorType,
  body?: PaymentForUpdateEntity1,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaymentEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `idempotencyKey` | `string` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`PaymentForUpdateEntity1 \| undefined`](../../doc/models/payment-for-update-entity-1.md) | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaymentEntity`](../../doc/models/payment-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const idempotencyKey = 'idempotency-key4';

const body: PaymentForUpdateEntity1 = {
  fromAccountId: 'ACCOUNT-123',
  toPayeeId: 'PAYEE-ABC',
  amount: 10.99,
  dueDate: '2021-08-17',
  merchantAccountId: 'MERCHANT-ACCOUNT-ID-0001',
};

try {
  const { result, ...httpResponse } = await paymentsController.schedulePayment(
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
  "fromAccountId": "ACCOUNT-123",
  "toPayeeId": "PAYEE-ABC",
  "amount": 10.99,
  "merchantAccountId": "MERCHANT-ACCOUNT-ID-0001",
  "dueDate": "2021-08-17",
  "paymentId": "PAYMENT-213",
  "status": "SCHEDULED"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Request is invalid | [`CustomError`](../../doc/models/custom-error.md) |
| 404 | Requested payment is invalid | [`CustomError`](../../doc/models/custom-error.md) |
| 409 | Duplicate Request | [`PaymentEntityError`](../../doc/models/payment-entity-error.md) |
| 422 | Account type not supported | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Get Payment

Get a payment

```ts
async getPayment(
  xFapiInteractionId: string,
  paymentId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaymentEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `paymentId` | `string` | Template, Required | Payment Identifier. Uniquely identifies a payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaymentEntity`](../../doc/models/payment-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const paymentId = 'paymentId2';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await paymentsController.getPayment(
    xFapiInteractionId,
    paymentId,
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
      "href": "/recurring-payment/RECURRING-PAYMENT-854",
      "rel": "recurringPayment"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | A payment with provided ID was not found | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Update Payment

Update a payment

```ts
async updatePayment(
  xFapiInteractionId: string,
  paymentId: string,
  idempotencyKey: string,
  fdxApiActorType?: FdxApiActorType,
  body?: PaymentForUpdateEntity2,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaymentEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `paymentId` | `string` | Template, Required | Payment Identifier. Uniquely identifies a payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `idempotencyKey` | `string` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`PaymentForUpdateEntity2 \| undefined`](../../doc/models/payment-for-update-entity-2.md) | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaymentEntity`](../../doc/models/payment-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const paymentId = 'paymentId2';

const idempotencyKey = 'idempotency-key4';

const body: PaymentForUpdateEntity2 = {
  fromAccountId: 'ACCOUNT-890',
  toPayeeId: 'PAYEE-XYZ',
  amount: 5,
  dueDate: '2021-08-30',
};

try {
  const { result, ...httpResponse } = await paymentsController.updatePayment(
    xFapiInteractionId,
    paymentId,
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
      "href": "/recurring-payment/RECURRING-PAYMENT-548",
      "rel": "recurringPayment"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Request is invalid | [`CustomError`](../../doc/models/custom-error.md) |
| 404 | Requested payment change is invalid | [`CustomError`](../../doc/models/custom-error.md) |
| 409 | Duplicate Request | [`PaymentEntityError`](../../doc/models/payment-entity-error.md) |
| 422 | Account type not supported | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Cancel Payment

Cancel a payment

```ts
async cancelPayment(
  xFapiInteractionId: string,
  paymentId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaymentEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `paymentId` | `string` | Template, Required | Payment Identifier. Uniquely identifies a payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaymentEntity`](../../doc/models/payment-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const paymentId = 'paymentId2';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await paymentsController.cancelPayment(
    xFapiInteractionId,
    paymentId,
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
  "fromAccountId": "ACCOUNT-123",
  "toPayeeId": "PAYEE-ABC",
  "amount": 10.99,
  "merchantAccountId": "MERCHANT-ACCOUNT-ID-0001",
  "dueDate": "2021-08-17",
  "paymentId": "PAYMENT-213",
  "recurringPaymentId": "RECURRING-PAYMENT-485",
  "cancelledTimestamp": "2021-03-14T13:29:19+0000",
  "status": "CANCELLED",
  "links": [
    {
      "href": "/recurring-payment/RECURRING-PAYMENT-845",
      "rel": "recurringPayment"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Payment cannot be modified or cancelled at this time. Likely due to the state that it is in | [`CustomError`](../../doc/models/custom-error.md) |
| 404 | A payment with provided ID was not found | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |

