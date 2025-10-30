# Payroll Information

```ts
const payrollInformationController = new PayrollInformationController(client);
```

## Class Name

`PayrollInformationController`

## Methods

* [Get Payroll Reports](../../doc/controllers/payroll-information.md#get-payroll-reports)
* [Get Payroll Report](../../doc/controllers/payroll-information.md#get-payroll-report)


# Get Payroll Reports

Search for the employee's latest payroll report

```ts
async getPayrollReports(
  xFapiInteractionId: string,
  reportType: PayrollReportType,
  fdxApiActorType?: FdxApiActorType,
  resultType?: ResultType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PayrollReportListEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `reportType` | [`PayrollReportType`](../../doc/models/payroll-report-type.md) | Query, Required | Whether to retrieve Verification of Employment ("VOE") or Verification of Income and Employment ("VOIE") reports |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `resultType` | [`ResultType \| undefined`](../../doc/models/result-type.md) | Query, Optional | Flag to indicate if you want a lightweight array of metadata (AccountDescriptor or Tax or Operations) or full item details (Account or a Tax subclass or Availability details). If set to 'lightweight', should only return the fields associated with the metadata entity. This field is not required, defaults to lightweight<br><br>**Default**: `ResultType.Lightweight` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PayrollReportListEntity`](../../doc/models/payroll-report-list-entity.md).

## Example Usage

```ts
const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const reportType = PayrollReportType.Voe;

const fdxApiActorType = FdxApiActorType.Batch;

const resultType = ResultType.Lightweight;

try {
  const { result, ...httpResponse } = await payrollInformationController.getPayrollReports(
    xFapiInteractionId,
    reportType,
    fdxApiActorType,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Input sent by client does not satisfy API specification | [`CustomError`](../../doc/models/custom-error.md) |
| 401 | Request lacks valid authentication credentials for the target resource | [`CustomError`](../../doc/models/custom-error.md) |
| 404 | Data not found for request parameters | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |


# Get Payroll Report

Retrieve the employee's specified payroll report

```ts
async getPayrollReport(
  reportId: string,
  xFapiInteractionId: string,
  fdxApiActorType?: FdxApiActorType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PayrollReportEntity>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reportId` | `string` | Template, Required | Specific reportId to retrieve<br><br>**Constraints**: *Maximum Length*: `256` |
| `xFapiInteractionId` | `string` | Header, Required | Unique identifier for this interaction |
| `fdxApiActorType` | [`FdxApiActorType \| undefined`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PayrollReportEntity`](../../doc/models/payroll-report-entity.md).

## Example Usage

```ts
const reportId = 'reportId6';

const xFapiInteractionId = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a';

const fdxApiActorType = FdxApiActorType.Batch;

try {
  const { result, ...httpResponse } = await payrollInformationController.getPayrollReport(
    reportId,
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
| 400 | Required input data not sent | [`CustomError`](../../doc/models/custom-error.md) |
| 404 | Payroll Report with provided ID was not found | [`CustomError`](../../doc/models/custom-error.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`CustomError`](../../doc/models/custom-error.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`CustomError`](../../doc/models/custom-error.md) |
| 503 | System is down for maintenance | [`CustomError`](../../doc/models/custom-error.md) |

