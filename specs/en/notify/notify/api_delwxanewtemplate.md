# Delete Template

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: delwxanewtemplate

Delete a template from the private template library

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/wxaapi/newtmpl/deltemplate?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.newtmpl.delTemplate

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
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "priTmplId",
    "Type": "string",
    "Required": "Yes",
    "Description": "The ID of the template to be deleted"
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

### 5.1 HTTPS request example

Request Example

```json
{
  "priTmplId": "wDYzYZVxobJivW9oMpSCpuvACOfJXQIoKUm0PY397Tc"
}
```

Response Example

```json
{
  "errmsg": "ok",
  "errcode": 0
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
    const result = await cloud.openapi({ convertCase: false }).subscribeMessage.deleteTemplate({
        "priTmplId": 'wDYzYZVxobJivW9oMpSCpuvACOfJXQIoKUm0PY397Tc'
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
  "errMsg": "openapi.subscribeMessage.deleteTemplate:ok",
  "errCode": 0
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
    "Error Code": "20002",
    "Error Description": "Invalid parameter",
    "Solution": ""
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret is incorrect when obtaining the access_token, or the access_token is invalid. Developers should verify the correctness of the AppSecret, or ensure that the API is being called for the correct Official Account."
  },
  {
    "Error Code": "200001",
    "Error Description": "System error",
    "Solution": "Please try again later\nEND"
  },
  {
    "Error Code": "200002",
    "Error Description": "",
    "Solution": "Invalid input parameters"
  },
  {
    "Error Code": "200014",
    "Error Description": "Invalid template ID (tid)",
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
