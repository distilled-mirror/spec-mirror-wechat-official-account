# Get Categories

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getCategory

This API is used to retrieve the Mini Program and Official Account categories for querying public templates.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/wxaapi/newtmpl/getcategory?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.newtmpl.getCategory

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

None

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
  },
  {
    "Parameter": "data",
    "Type": "objarray",
    "Description": "Category List"
  }
]
```

">

### Res.data(Array) `Object Payload`

Category List

```json
[
  {
    "Parameter": "id",
    "Type": "number",
    "Description": "Category ID, required for querying the public template library."
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Description": "Chinese name of the category."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

### 5.1 HTTPS Request Example

Request Example

``` json
GET https://api.weixin.qq.com/wxaapi/newtmpl/getcategory?access_token=ACCESS_TOKEN
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "data": [
    {
      "id": 616,
      "name": "Bus"
    }
  ]
}
```

### 5.2 Cloud Function Call Example

Request Example

``` js
const cloud = require('wx-server-sdk')
cloud.init({
  env: cloud.DYNAMIC_CURRENT_ENV,
})
exports.main = async (event, context) => {
  try {
    const result = await cloud.openapi.subscribeMessage.getCategory({})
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
  "errMsg": "openapi.subscribeMessage.getCategory:ok",
  "data": [
    {
      "id": 616,
      "name": "Bus"
    }
  ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "404",
    "Error Description": "404 not found",
    "Solution": "Please check if the calling method is incorrect [get|post]."
  },
  {
    "Error Code": "20001",
    "Error Description": "System Error",
    "Solution": "Please try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect when obtaining the access_token, or the access_token is invalid. Developers should carefully verify the correctness of the AppSecret or check if the API is being called for the appropriate Official Account."
  },
  {
    "Error Code": "200100",
    "Error Description": "Invalid account type.",
    "Solution": "Please use a Mini Program account to call this API."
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
