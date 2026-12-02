# Create Store Mini Program

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: applywxastore

This API is used to create the entity information for a Store Mini Program.

The review process begins only after confirmation by the Official Account administrator.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/wxa/apply_merchant?access_token=ACCESS_TOKEN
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
    "Parameter": "first_catid",
    "Type": "number",
    "Required": "Yes",
    "Description": "Primary category ID"
  },
  {
    "Parameter": "second_catid",
    "Type": "number",
    "Required": "Yes",
    "Description": "Secondary category ID"
  },
  {
    "Parameter": "headimg_mediaid",
    "Type": "string",
    "Required": "Yes",
    "Description": "Temporary material media ID for the avatar (supports JPG and PNG image formats)"
  },
  {
    "Parameter": "nickname",
    "Type": "string",
    "Required": "Yes",
    "Description": "Nickname of the Store Mini Program. The name length must be 4-30 characters (one Chinese character counts as two)."
  },
  {
    "Parameter": "intro",
    "Type": "string",
    "Required": "Yes",
    "Description": "Introduction of the Store Mini Program"
  },
  {
    "Parameter": "qualification_list",
    "Type": "string",
    "Required": "Yes",
    "Description": "Category-related qualifications, temporary material media ID"
  },
  {
    "Parameter": "org_code",
    "Type": "string",
    "Required": "No",
    "Description": "Business license or organization code certificate, temporary material media ID"
  },
  {
    "Parameter": "other_files",
    "Type": "string",
    "Required": "No",
    "Description": "Supplementary materials, temporary material media ID"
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
  "first_catid": 476,
  "second_catid": 477,
  "qualification_list": "RTZgKZ386yFn5kQSWLTxe4bqxwgzGBjs3OE02cg9CVQk1wRVE3c8fjUFX7jvpi-P",
  "headimg_mediaid": "RTZgKZ386yFn5kQSWLTxe4bqxwgzGBjs3OE02cg9CVQk1wRVE3c8fjUFX7jvpi-P",
  "nickname": "hardenzhang308",
  "intro": "hardenzhangtest",
  "org_code": "",
  "other_files": ""
}
```

Response Example

``` json
{
  "errcode" : 0,
  "errmsg" : "ok"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Incorrect AppSecret when obtaining the access_token, or the access_token is invalid. Developers are advised to carefully verify the correctness of the AppSecret, or check whether the API is being called for the correct Official Account."
  },
  {
    "Error Code": "43104",
    "Error Description": "this appid does not have permission",
    "Solution": "No call permission. Currently open only to the E-commerce category (specifically including the following primary categories: E-commerce Platforms, Merchant Self-operated, Cross-border E-commerce)."
  },
  {
    "Error Code": "85024",
    "Error Description": "Additional information is required",
    "Solution": "You must fill in the \u0000INLINECODE_3\u0000 and \u0000INLINECODE_4\u0000 fields"
  },
  {
    "Error Code": "85025",
    "Error Description": "this phone reach bind limit",
    "Solution": "The number of registered administrator mobile phones has exceeded the limit; this entity cannot be used to open a store."
  },
  {
    "Error Code": "85026",
    "Error Description": "this wechat account reach bind limit",
    "Solution": "This WeChat ID is already bound to 5 administrators. Please use a different WeChat ID to complete the information registration."
  },
  {
    "Error Code": "85027",
    "Error Description": "this idcard reach bind limit",
    "Solution": "This administrator ID card has been registered 5 times. Please use a different ID card to complete the user information registration."
  },
  {
    "Error Code": "85028",
    "Error Description": "this contractor reach bind limit",
    "Solution": "The number of registrations for this entity has exceeded the limit; this entity cannot be used to open a store."
  },
  {
    "Error Code": "85029",
    "Error Description": "nickname has used",
    "Solution": "The merchant name is already in use. Please try a different name."
  },
  {
    "Error Code": "85030",
    "Error Description": "invalid nickname size",
    "Solution": "The name length must be 4-30 characters (one Chinese character counts as two). It must not contain special characters or reserved words such as \"WeChat\"."
  },
  {
    "Error Code": "85031",
    "Error Description": "nickname is forbidden",
    "Solution": "This name cannot be used."
  },
  {
    "Error Code": "85032",
    "Error Description": "nickname is complained",
    "Solution": "This name is within the infringement complaint protection period. Applications are temporarily not supported. Please submit a new name."
  },
  {
    "Error Code": "85033",
    "Error Description": "nickname is illegal",
    "Solution": "The name must not contain content that violates the Public Platform Agreement, relevant laws, regulations, or policies, and must not use reserved words such as \"WeChat\"."
  },
  {
    "Error Code": "85034",
    "Error Description": "nickname is protected",
    "Solution": "The merchant name is within the 15-day protection period after renaming. Please try a different name."
  },
  {
    "Error Code": "85035",
    "Error Description": "nickname is forbidden for different contractor",
    "Solution": "Application is only allowed if the entity is the same as that of the account."
  },
  {
    "Error Code": "85036",
    "Error Description": "introduction is illegal",
    "Solution": "The introduction must not contain false information, impersonation, use of others' names, content likely to cause confusion or misunderstanding, or content prohibited by laws, regulations, and policies."
  },
  {
    "Error Code": "85049",
    "Error Description": "reach headimg or introduction quota limit",
    "Solution": "The monthly limit for modifying the avatar or introduction has been reached."
  },
  {
    "Error Code": "85050",
    "Error Description": "verifying  don't apply again",
    "Solution": "The request is under review. Please do not resubmit."
  },
  {
    "Error Code": "85053",
    "Error Description": "please apply merchant first",
    "Solution": "Please successfully create the store before calling this API."
  },
  {
    "Error Code": "85056",
    "Error Description": "mediaid is invalid",
    "Solution": "Invalid temporary media ID"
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
