# Query Authorization Information

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: invoiceBizGetAuthData

The collecting entity can call this API to query whether the order has been authorized by the user.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/card/invoice/getauthdata?access_token=ACCESS_TOKEN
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
    "Example": "ACCESS_TOKEN",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "order_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Order order_id"
  },
  {
    "Parameter": "s_pappid",
    "Type": "string",
    "Required": "Yes",
    "Description": "Finance bureau ID"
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
    "Description": "Error code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error message"
  },
  {
    "Parameter": "invoice_status",
    "Type": "string",
    "Description": "Invoice status"
  },
  {
    "Parameter": "auth_time",
    "Type": "number",
    "Description": "Authorization timestamp"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
    "s_pappid": "wx123456",
    "order_id": "123456"
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "invoice_status": "auth success",
  "auth_time": 1480342498
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40078",
    "Error Description": "invalid card status",
    "Solution": "card_id is not authorized. If a developer encounters this error in the sandbox environment, it is mainly because the WeChat account calling the API has not been added to the test whitelist. If a developer encounters this error in the production environment, it may be because the Official Account calling the API does not have card ticket permissions, or the time interval between creating the card_id and inserting the card is too short."
  },
  {
    "Error Code": "72015",
    "Error Description": "unauthorized create invoice",
    "Solution": "No operation permission. Please check if the corresponding permission has been enabled."
  },
  {
    "Error Code": "72031",
    "Error Description": "invalid params",
    "Solution": "Invalid parameter. This may be due to invalid parameter names in the request or parameter values that fail backend validation."
  },
  {
    "Error Code": "72035",
    "Error Description": "biz reject insert",
    "Solution": "The fiscal electronic invoice has been refused. If the order_id used as a parameter has previously called the invoice refusal API, using this order_id again to insert the card will trigger this error."
  },
  {
    "Error Code": "72036",
    "Error Description": "invoice is busy",
    "Solution": "The fiscal electronic invoice status is being modified. Please try again later."
  },
  {
    "Error Code": "72038",
    "Error Description": "invoice order never auth",
    "Solution": "The order is not authorized. This may be caused by a mismatch between the finance bureau's s_pappid, the collecting entity's appid, and the order order_id."
  },
  {
    "Error Code": "72040",
    "Error Description": "invoice pdf error",
    "Solution": "Invalid PDF. Please provide a valid PDF file."
  },
  {
    "Error Code": "72042",
    "Error Description": "billing_code and billing_no repeated",
    "Solution": "Duplicate invoice number and invoice code."
  },
  {
    "Error Code": "72043",
    "Error Description": "billing_code or billing_no size error",
    "Solution": "Incorrect invoice number and invoice code."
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
