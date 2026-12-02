# Delete a Customer Service Account

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: delkfaccount

This API is used to delete a customer service account.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/customservice/kfaccount/del?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 1, 6, 19, 100-101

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
    "Parameter": "kf_account",
    "Type": "string",
    "Required": "Yes",
    "Description": "The full customer service account, formatted as: account prefix@Official Account WeChat ID"
  },
  {
    "Parameter": "business_id",
    "Type": "string",
    "Required": "No",
    "Description": "The \u0000INLINECODE_2\u0000 of the customer service sub- Merchant. \u0000INLINECODE_3\u0000 is not required for standard customer service accounts."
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
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "kf_account" : "test1@test"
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
    "Error Code": "0",
    "Error Description": "ok or in a normal state",
    "Solution": "\"ok\" indicates the status changed from abnormal to normal. \"in a normal state\" indicates it was already normal."
  },
  {
    "Error Code": "40003",
    "Error Description": "Invalid OpenID",
    "Solution": ""
  },
  {
    "Error Code": "40005",
    "Error Description": "Unsupported media type",
    "Solution": ""
  },
  {
    "Error Code": "40009",
    "Error Description": "Invalid media file length",
    "Solution": ""
  },
  {
    "Error Code": "65400",
    "Error Description": "please enable new custom service or wait for a while if you have enabled",
    "Solution": "API is unavailable. The new version of the customer service feature has not been enabled or upgraded."
  },
  {
    "Error Code": "65401",
    "Error Description": "invalid custom service account",
    "Solution": "Invalid customer service account"
  },
  {
    "Error Code": "65402",
    "Error Description": "The customer service account has not been bound to a WeChat ID and cannot be used.",
    "Solution": ""
  },
  {
    "Error Code": "65403",
    "Error Description": "Invalid customer service nickname",
    "Solution": ""
  },
  {
    "Error Code": "65404",
    "Error Description": "Invalid customer service account",
    "Solution": ""
  },
  {
    "Error Code": "65405",
    "Error Description": "The maximum number of accounts has been reached. No more can be added.",
    "Solution": ""
  },
  {
    "Error Code": "65406",
    "Error Description": "The customer service account already exists.",
    "Solution": ""
  },
  {
    "Error Code": "65407",
    "Error Description": "The invitee is already a customer service agent for this Mini Program.",
    "Solution": ""
  },
  {
    "Error Code": "65408",
    "Error Description": "This Mini Program has already sent an invitation to this WeChat ID.",
    "Solution": ""
  },
  {
    "Error Code": "65409",
    "Error Description": "Invalid WeChat ID",
    "Solution": ""
  },
  {
    "Error Code": "65410",
    "Error Description": "The invitee has reached the maximum number of Mini Program customer service bindings.",
    "Solution": ""
  },
  {
    "Error Code": "65411",
    "Error Description": "The account already has a pending invitation. Duplicate invitations are not allowed.",
    "Solution": ""
  },
  {
    "Error Code": "65412",
    "Error Description": "The account is already bound to a WeChat ID. Invitation is not allowed.",
    "Solution": ""
  },
  {
    "Error Code": "65413",
    "Error Description": "No session information exists for the corresponding user.",
    "Solution": ""
  },
  {
    "Error Code": "65414",
    "Error Description": "The customer is currently being served by another customer service agent.",
    "Solution": ""
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "✔",
    "Official Account": "Certified Only",
    "Service Account": "Certified Only",
    "Mini Game": "✔"
  }
]
```

- ✔：This account type can call this API。
- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
