# Submit Tax Forms

```ts
const submitTaxFormsController = new SubmitTaxFormsController(client);
```

## Class Name

`SubmitTaxFormsController`

## Methods

* [Create Tax Form](../../doc/controllers/submit-tax-forms.md#create-tax-form)
* [Update Tax Form](../../doc/controllers/submit-tax-forms.md#update-tax-form)


# Create Tax Form

Submit the data for a specific tax document

```ts
async createTaxForm(
  authorization: string,
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  body?: TaxStatement1,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TaxStatement2>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `string` | Header, Required | The [Authorization HTTP request header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) provides credentials to allow access to a protected resources |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`TaxStatement1 \| undefined`](../../doc/models/tax-statement-1.md) | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TaxStatement2`](../../doc/models/tax-statement-2.md).

## Example Usage

```ts
const authorization = 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkZEWCBUYXggVEYgUnVsZXMiLCJpYXQiOjE1MTYyMzkwMjJ9.SZGaxSt9EXqK1GbYTckZbygBDiqS1KaZybzzqf2VxOw';

const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const fdxApiActorType = FdxApiActorType.Batch;

const body: TaxStatement1 = {
  taxYear: 2023,
};

try {
  const { result, ...httpResponse } = await submitTaxFormsController.createTaxForm(
    authorization,
    xFapiInteractionId,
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
| 400 | Tax Form type is not supported | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Update Tax Form

Update tax document. Allows you to upload and replace binaries or json document

```ts
async updateTaxForm(
  taxFormId: string,
  authorization: string,
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  body?: TaxStatement6,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `taxFormId` | `string` | Template, Required | The unique ID for this tax form or tax statement<br><br>**Constraints**: *Maximum Length*: `256` |
| `authorization` | `string` | Header, Required | The [Authorization HTTP request header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) provides credentials to allow access to a protected resources |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `body` | [`TaxStatement6 \| undefined`](../../doc/models/tax-statement-6.md) | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const taxFormId = 'taxFormId2';

const authorization = 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkZEWCBUYXggVEYgUnVsZXMiLCJpYXQiOjE1MTYyMzkwMjJ9.SZGaxSt9EXqK1GbYTckZbygBDiqS1KaZybzzqf2VxOw';

const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const fdxApiActorType = FdxApiActorType.Batch;

const body: TaxStatement6 = {
  taxYear: 2023,
};

try {
  const { result, ...httpResponse } = await submitTaxFormsController.updateTaxForm(
    taxFormId,
    authorization,
    xFapiInteractionId,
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
| 415 | Server does not support the content type uploaded | [`CustomError`](../../doc/models/custom-error.md) |

