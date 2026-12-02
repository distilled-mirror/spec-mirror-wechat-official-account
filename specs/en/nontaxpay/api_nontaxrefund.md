# Utility Bill Payment Order Refund

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: nontaxrefund

This API is used for refunding utility bill payment orders.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/nontax/refund?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API does not support third-party platform calls.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md)"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "appid",
    "Type": "string",
    "Required": "Yes",
    "Description": "appid"
  },
  {
    "Parameter": "order_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Order number"
  },
  {
    "Parameter": "reason",
    "Type": "string",
    "Required": "Yes",
    "Description": "Refund reason"
  },
  {
    "Parameter": "refund_fee",
    "Type": "number",
    "Required": "No",
    "Description": "Refund amount (unit: cent). Required for partial refunds."
  },
  {
    "Parameter": "refund_out_id",
    "Type": "string",
    "Required": "No",
    "Description": "Refund order number (unique for each partial refund). Required for partial refunds."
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
    "Description": "Return code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Return code description"
  },
  {
    "Parameter": "refund_order_id",
    "Type": "string",
    "Description": "Refund order number"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
    "appid":"wx6cc9648de104270d",
    "order_id":"AQCAGxwqp6-aBeIKDJ7fvb6x3dZt",
    "reason":"Duplicate payment online and offline, cancellation receipt number is DA01651861"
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
    "Solution": "access_token is invalid or not the latest obtained access_token. Please ensure the validity of the access_token."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "Certified Only",
    "Official Account": "Certified Only",
    "Service Account": "Certified Only"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
