# Reject Invoice Request

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: invoicebizrejectinsert

After the user completes authorization, Merchant can invoke this API to reject the invoice request and notify the user if incorrect information is submitted or a refund occurs.

Once an invoice request is rejected, the order cannot be invoiced again for that user. A rejected order cannot be reused. To reissue an invoice, a new order_id must be used to obtain an authorization link and allow the user to authorize again.

The notification message received by the user after the API call is shown in the figure below:
![](https://mmbiz.qpic.cn/mmbiz_png/PiajxSqBRaEJsqKkSJGg4TJaOxRGecbtOgI6ictdeopotbtRIabfbQ6hECA0GgKJU2MlEXUWulTPX2pa34Zb1DdA/0?wx_fmt=png)

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/card/invoice/rejectinsert?access_token=ACCESS_TOKEN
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
    "Parameter": "s_pappid",
    "Type": "string",
    "Required": "Yes",
    "Description": "The identifier of the invoicing platform on WeChat, provided by the invoicing platform to Merchant"
  },
  {
    "Parameter": "order_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Order ID"
  },
  {
    "Parameter": "reason",
    "Type": "string",
    "Required": "Yes",
    "Description": "The merchant's explanation for rejecting the invoice, such as duplicate invoicing, invalid recipient information, or inability to invoice due to returned goods"
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Required": "No",
    "Description": "Redirect link to guide the user to the next step, such as reinitiating the invoice request, re-entering recipient information, or displaying order status"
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
    "Description": "Error description"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
    "s_pappid": "d3JCEfhGLW+q0iGP+o9",
    "order_id": "111229",
    "reason": "1234",
    url": "http://URL address"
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
    "Solution": "The access_token is invalid or not the latest one obtained. Developers should verify the validity of the access_token."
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
