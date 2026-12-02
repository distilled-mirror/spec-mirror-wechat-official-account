# Retrieve Keywords from a Template

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getpubnewtemplatekeywords

This API is used to retrieve the list of keywords under a template title.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/wxaapi/newtmpl/getpubtemplatekeywords?access_token=ACCESS_TOKEN&tid=TID
```

### Cloud Call

- Call Method: officialAccount.newtmpl.getPubTemplateKeywords

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 18, 89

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
  },
  {
    "Parameter": "tid",
    "Type": "string",
    "Required": "Yes",
    "Description": "Template title ID, which can be obtained via the API."
  }
]
```

### Request Body `Request Payload`

None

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
    "Parameter": "count",
    "Type": "number",
    "Description": "Total number of template titles"
  },
  {
    "Parameter": "data",
    "Type": "objarray",
    "Description": "Keyword list"
  }
]
```

">

### Res.data(Array) `Object Payload`

Keyword list

```json
[
  {
    "Parameter": "kid",
    "Type": "number",
    "Description": "Keyword ID, required when selecting a template."
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Description": "Keyword content"
  },
  {
    "Parameter": "example",
    "Type": "string",
    "Description": "Example corresponding to the keyword content"
  },
  {
    "Parameter": "rule",
    "Type": "string",
    "Description": "Parameter type"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

### 5.1 HTTPS request example

Request Example

```bash
https://api.weixin.qq.com/wxaapi/newtmpl/getpubtemplatekeywords?access_token=ACCESS_TOKEN&tid=99
```

Response Example

```json
{
  "errcode": 0,
  "errmsg": "ok",
  "data": [
    {
      "kid": 1,
      "name": "Item name",
      "example": "Name",
      "rule": "thing"
    }
  ]
}
```

### 5.2 Cloud function call example

Request Example

```js
const cloud = require('wx-server-sdk')
cloud.init({
  env: cloud.DYNAMIC_CURRENT_ENV,
})
exports.main = async (event, context) => {
  try {
    const result = await cloud.openapi.subscribeMessage.getPubTemplateKeyWordsById({
        "tid": ''
      })
    return result
  } catch (err) {
    return err
  }
}
```

Response Example

```json
{
  "errCode": 0,
  "errMsg": "openapi.subscribeMessage.getPubTemplateKeyWordsById:ok",
  "data": [
    {
      "kid": 1,
      "name": "Item name",
      "example": "Name",
      "rule": "thing"
    }
  ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "20001",
    "Error Description": "System error",
    "Solution": ""
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret error when retrieving access_token, or access_token is invalid. Developers should carefully verify the correctness of the AppSecret, or check whether they are calling the API for the appropriate Official Account."
  },
  {
    "Error Code": "200002",
    "Error Description": "Invalid input parameters",
    "Solution": ""
  },
  {
    "Error Code": "200014",
    "Error Description": "Invalid template tid parameter",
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
