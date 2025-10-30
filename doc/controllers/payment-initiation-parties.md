# Payment Initiation Parties

```ts
const paymentInitiationPartiesController = new PaymentInitiationPartiesController(client);
```

## Class Name

`PaymentInitiationPartiesController`

## Methods

* [Create Payment Initiation Party](../../doc/controllers/payment-initiation-parties.md#create-payment-initiation-party)
* [List Payment Initiation Parties](../../doc/controllers/payment-initiation-parties.md#list-payment-initiation-parties)
* [Get Payment Initiation Party](../../doc/controllers/payment-initiation-parties.md#get-payment-initiation-party)
* [Update Payment Initiation Party](../../doc/controllers/payment-initiation-parties.md#update-payment-initiation-party)
* [Delete Payment Initiation Party](../../doc/controllers/payment-initiation-parties.md#delete-payment-initiation-party)
* [Create Payment Method](../../doc/controllers/payment-initiation-parties.md#create-payment-method)
* [Get Payment Method Registration](../../doc/controllers/payment-initiation-parties.md#get-payment-method-registration)
* [Delete Payment Method Registration](../../doc/controllers/payment-initiation-parties.md#delete-payment-method-registration)
* [Update Payment Method Registration](../../doc/controllers/payment-initiation-parties.md#update-payment-method-registration)


# Create Payment Initiation Party

Create a payment initiation party associated with a customer profile

```ts
async createPaymentInitiationParty(
  xFapiInteractionId: string,
  idempotencyKey: string,
  fdxApiActorType?: FdxApiActorType,
  body?: PaymentInitiationPartyEntity,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaymentInitiationPartyCreateResponseEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `idempotencyKey` | `string` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`PaymentInitiationPartyEntity \| undefined`](../../doc/models/payment-initiation-party-entity.md) | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaymentInitiationPartyCreateResponseEntity`](../../doc/models/payment-initiation-party-create-response-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const idempotencyKey = 'idempotency-key4';

const fdxApiActorType = FdxApiActorType.Batch;

const body: PaymentInitiationPartyEntity = {
  name: 'name6',
  type: PartyType.Merchant,
  expiresTimestamp: '07/15/2021 14:46:41',
};

try {
  const { result, ...httpResponse } = await paymentInitiationPartiesController.createPaymentInitiationParty(
    xFapiInteractionId,
    idempotencyKey,
    fdxApiActorType,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# List Payment Initiation Parties

Retrieve the payment initiation parties associated with a customer profile

```ts
async listPaymentInitiationParties(
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  offset?: string,
  limit?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaymentInitiationPartiesEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `offset` | `string \| undefined` | Query, Optional | Opaque cursor used by the provider to send the next set of records |
| `limit` | `number \| undefined` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaymentInitiationPartiesEntity`](../../doc/models/payment-initiation-parties-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await paymentInitiationPartiesController.listPaymentInitiationParties(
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Get Payment Initiation Party

Retrieve the payment initiation party details by ID

```ts
async getPaymentInitiationParty(
  xFapiInteractionId: string,
  paymentInitiationPartyId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaymentInitiationPartyEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `paymentInitiationPartyId` | `string` | Template, Required | This is an unique identifier of a payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaymentInitiationPartyEntity`](../../doc/models/payment-initiation-party-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const paymentInitiationPartyId = 'paymentInitiationPartyId8';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await paymentInitiationPartiesController.getPaymentInitiationParty(
    xFapiInteractionId,
    paymentInitiationPartyId,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Update Payment Initiation Party

Update the payment initiation party associated with a customer profile

```ts
async updatePaymentInitiationParty(
  xFapiInteractionId: string,
  paymentInitiationPartyId: string,
  idempotencyKey: string,
  fdxApiActorType?: FdxApiActorType,
  body?: PaymentInitiationPartyEntity,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `paymentInitiationPartyId` | `string` | Template, Required | This is an unique identifier of a payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `idempotencyKey` | `string` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`PaymentInitiationPartyEntity \| undefined`](../../doc/models/payment-initiation-party-entity.md) | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const paymentInitiationPartyId = 'paymentInitiationPartyId8';

const idempotencyKey = 'idempotency-key4';

const fdxApiActorType = FdxApiActorType.Batch;

const body: PaymentInitiationPartyEntity = {
  name: 'name6',
  type: PartyType.Merchant,
  expiresTimestamp: '07/15/2021 14:46:41',
};

try {
  const { result, ...httpResponse } = await paymentInitiationPartiesController.updatePaymentInitiationParty(
    xFapiInteractionId,
    paymentInitiationPartyId,
    idempotencyKey,
    fdxApiActorType,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Delete Payment Initiation Party

Remove the payment initiation party associated with a customer profile

```ts
async deletePaymentInitiationParty(
  xFapiInteractionId: string,
  paymentInitiationPartyId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `paymentInitiationPartyId` | `string` | Template, Required | This is an unique identifier of a payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const paymentInitiationPartyId = 'paymentInitiationPartyId8';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await paymentInitiationPartiesController.deletePaymentInitiationParty(
    xFapiInteractionId,
    paymentInitiationPartyId,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Create Payment Method

Registration of a payment initiation party to a payment method

```ts
async createPaymentMethod(
  xFapiInteractionId: string,
  paymentInitiationPartyId: string,
  idempotencyKey: string,
  fdxApiActorType?: FdxApiActorType,
  body?: PaymentInitiationPartyToPaymentMethodEntity,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaymentInitiationPartyMethodCreateResponseEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `paymentInitiationPartyId` | `string` | Template, Required | This is an unique identifier of a payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `idempotencyKey` | `string` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`PaymentInitiationPartyToPaymentMethodEntity \| undefined`](../../doc/models/payment-initiation-party-to-payment-method-entity.md) | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaymentInitiationPartyMethodCreateResponseEntity`](../../doc/models/payment-initiation-party-method-create-response-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const paymentInitiationPartyId = 'paymentInitiationPartyId8';

const idempotencyKey = 'idempotency-key4';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await paymentInitiationPartiesController.createPaymentMethod(
    xFapiInteractionId,
    paymentInitiationPartyId,
    idempotencyKey,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Get Payment Method Registration

Retrieve the details of a payment method registered with a payment initiation party

```ts
async getPaymentMethodRegistration(
  xFapiInteractionId: string,
  paymentInitiationPartyId: string,
  paymentMethodRegistrationId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaymentInitiationPartyToPaymentMethodEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `paymentInitiationPartyId` | `string` | Template, Required | This is an unique identifier of a payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `paymentMethodRegistrationId` | `string` | Template, Required | Registration identifier between a payment initiation party and a payment method<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaymentInitiationPartyToPaymentMethodEntity`](../../doc/models/payment-initiation-party-to-payment-method-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const paymentInitiationPartyId = 'paymentInitiationPartyId8';

const paymentMethodRegistrationId = 'paymentMethodRegistrationId4';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await paymentInitiationPartiesController.getPaymentMethodRegistration(
    xFapiInteractionId,
    paymentInitiationPartyId,
    paymentMethodRegistrationId,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Delete Payment Method Registration

Remove the registered payment method from a payment initiation party

```ts
async deletePaymentMethodRegistration(
  xFapiInteractionId: string,
  paymentInitiationPartyId: string,
  paymentMethodRegistrationId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `paymentInitiationPartyId` | `string` | Template, Required | This is an unique identifier of a payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `paymentMethodRegistrationId` | `string` | Template, Required | Registration identifier between a payment initiation party and a payment method<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const paymentInitiationPartyId = 'paymentInitiationPartyId8';

const paymentMethodRegistrationId = 'paymentMethodRegistrationId4';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await paymentInitiationPartiesController.deletePaymentMethodRegistration(
    xFapiInteractionId,
    paymentInitiationPartyId,
    paymentMethodRegistrationId,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Update Payment Method Registration

Update the payment method registration associated with payment initiation party

```ts
async updatePaymentMethodRegistration(
  xFapiInteractionId: string,
  paymentInitiationPartyId: string,
  paymentMethodRegistrationId: string,
  fdxApiActorType?: FdxApiActorType,
  body?: PaymentInitiationPartyToPaymentMethodEntity,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `paymentInitiationPartyId` | `string` | Template, Required | This is an unique identifier of a payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `paymentMethodRegistrationId` | `string` | Template, Required | Registration identifier between a payment initiation party and a payment method<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`PaymentInitiationPartyToPaymentMethodEntity \| undefined`](../../doc/models/payment-initiation-party-to-payment-method-entity.md) | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const paymentInitiationPartyId = 'paymentInitiationPartyId8';

const paymentMethodRegistrationId = 'paymentMethodRegistrationId4';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await paymentInitiationPartiesController.updatePaymentMethodRegistration(
    xFapiInteractionId,
    paymentInitiationPartyId,
    paymentMethodRegistrationId,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |

