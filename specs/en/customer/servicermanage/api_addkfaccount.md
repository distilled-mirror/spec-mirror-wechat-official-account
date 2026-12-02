# Add Customer Service Account

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: addkfaccount

This API is used to add customer service accounts for Official Accounts and Mini Program. A maximum of 100 customer service accounts can be added per account.

If the account is an Official Account, you must first set the WeChat ID for the Official Account on the Official Platform website before using this capability.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/customservice/kfaccount/add?access_token=ACCESS_TOKEN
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
    "Example": "test1@test",
    "Description": "Complete customer service account. Format: Account Prefix@Official Account WeChat ID. The account prefix allows up to 10 characters and must consist of English letters, digits, or underscores. The suffix is the Official Account WeChat ID, which must not exceed 30 characters."
  },
  {
    "Parameter": "nickname",
    "Type": "string",
    "Required": "Yes",
    "Example": "Customer Service 1",
    "Description": "Customer service nickname. Maximum length is 16 characters."
  },
  {
    "Parameter": "business_id",
    "Type": "string",
    "Required": "No",
    "Example": "-",
    "Description": "The business_id of the customer service sub- Merchant. The business_id field is not required for regular account customer services."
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
    "Description": "Error Description"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "kf_account" : "test1@test",
  "nickname" : "Customer Service 1"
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
    "Solution": "\"ok\" indicates a transition from an abnormal to a normal state; \"in a normal state\" indicates that the state was already normal."
  },
  {
    "Error Code": "40003",
    "Error Description": "Invalid openid.",
    "Solution": ""
  },
  {
    "Error Code": "40005",
    "Error Description": "Unsupported media type.",
    "Solution": ""
  },
  {
    "Error Code": "40009",
    "Error Description": "Invalid media file length.",
    "Solution": ""
  },
  {
    "Error Code": "65400",
    "Error Description": "please enable new custom service or wait for a while if you have enabled",
    "Solution": "API is unavailable, meaning the new customer service feature has not been enabled or upgraded."
  },
  {
    "Error Code": "65401",
    "Error Description": "Invalid customer service account.",
    "Solution": ""
  },
  {
    "Error Code": "65402",
    "Error Description": "The customer service account has not yet been bound to a WeChat ID and cannot be put into use.",
    "Solution": ""
  },
  {
    "Error Code": "65403",
    "Error Description": "illegal nickname",
    "Solution": "Invalid customer service nickname."
  },
  {
    "Error Code": "65404",
    "Error Description": "illegal custom service account",
    "Solution": "Invalid customer service account."
  },
  {
    "Error Code": "65405",
    "Error Description": "custom service account number reach limit",
    "Solution": "The maximum number of accounts has been reached; no more can be added."
  },
  {
    "Error Code": "65406",
    "Error Description": "custom service account exists",
    "Solution": "The customer service account already exists."
  },
  {
    "Error Code": "65407",
    "Error Description": "The invited user is already a customer service agent for this Mini Program.",
    "Solution": ""
  },
  {
    "Error Code": "65408",
    "Error Description": "This Mini Program already has a pending invitation for this WeChat ID.",
    "Solution": ""
  },
  {
    "Error Code": "65409",
    "Error Description": "Invalid WeChat ID.",
    "Solution": ""
  },
  {
    "Error Code": "65410",
    "Error Description": "The invited user has reached the limit for the number of Mini Program customer service accounts they can bind.",
    "Solution": ""
  },
  {
    "Error Code": "65411",
    "Error Description": "The account already has a pending invitation requiring confirmation; duplicate invitations are not allowed.",
    "Solution": ""
  },
  {
    "Error Code": "65412",
    "Error Description": "The account is already bound to a WeChat ID; invitation is not allowed.",
    "Solution": ""
  },
  {
    "Error Code": "65413",
    "Error Description": "Conversation information for the corresponding user does not exist.",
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
