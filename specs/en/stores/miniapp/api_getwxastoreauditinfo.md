# Retrieve the review result of a store's Mini Program

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getwxastoreauditinfo

This API is used to retrieve the review result of a store's Mini Program.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/wxa/get_merchant_audit_info?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 8-10, 13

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
    "Parameter": "audit_id",
    "Type": "number",
    "Required": "Yes",
    "Description": "The ID of the review order."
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
    "Description": "Error code."
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error description."
  },
  {
    "Parameter": "data",
    "Type": "object",
    "Description": "Review result."
  }
]
```

### Res.data `Object Payload`

Review result.

```json
[
  {
    "Parameter": "audit_id",
    "Type": "number",
    "Description": "The ID of the review order."
  },
  {
    "Parameter": "status",
    "Type": "number",
    "Description": "Review status. 0: Not submitted for review, 1: Review successful, 2: Under review, 3: Review failed, 4: Rejected by administrator."
  },
  {
    "Parameter": "reason",
    "Type": "number",
    "Description": "If the review status is 3 or 4, the reason field lists the cause of the failure."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{}
```

Response Example

``` json
{
  "errcode":0,
  "errmsg":"ok",
  "data": {
    "audit_id": 414569513,
    "status": 1,
    "reason": ""
  }
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret used to obtain the access_token is incorrect, or the access_token is invalid. Please verify the correctness of the AppSecret, or ensure that the API is being called for the correct Official Account.\nEND"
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
