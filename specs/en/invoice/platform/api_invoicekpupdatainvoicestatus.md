# Update Invoice Card Status

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: invoicekpupdatainvoicestatus

When the invoice platform is notified of a change in invoice status (such as being red-offset or reimbursed), it must update the status of the invoice card in the user's Wallet. This ensures the availability of the invoice card and prevents invalid or duplicate reimbursements.

This interface is primarily used by the invoice platform to update the reimbursement status of invoices obtained from other channels. For enterprise reimbursement, please refer to the Enterprise Reimbursement Electronic Invoices section.

Currently, a red-offset electronic invoice in WeChat is reflected as the corresponding invoice card being written off. You can call this interface and set the invoice card status to "INVOICE_REIMBURSE_CANCEL" to achieve this.

For specific invoice statuses, please refer to the Invoice Status List.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/card/invoice/platform/updatestatus?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 26

- After the service provider obtains one of the permission set authorizations, it can use [authorizer_access_token](/doc/oplatform/developers/dev/AuthorizerAccessToken.en.md) to call on behalf of Merchant, for details please refer to [Third-party Call](/doc/oplatform/Third-party_Platforms/2.0/Before_Develop/call_interface.en.md) documentation.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "card_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Invoice ID"
  },
  {
    "Parameter": "code",
    "Type": "string",
    "Required": "Yes",
    "Description": "Invoice Code"
  },
  {
    "Parameter": "reimburse_status",
    "Type": "string",
    "Required": "Yes",
    "Description": "Invoice Reimbursement Status"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "errcode",
    "Type": "number",
    "Description": "Error Code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error Message"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
	"card_id": "pjZ8Yt7Um2jYxzneP8GomnxoVFWo",
	"code": "186921658591",
	"reimburse_status": "INVOICE_REIMBURSE_INIT"
}
```

Response Example

``` json
{
	"errcode": 0,
	"errmsg": "ok"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or not the latest one. Developers are advised to verify the validity of the access_token."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "✔",
    "Service Account": "✔"
  }
]
```

- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
