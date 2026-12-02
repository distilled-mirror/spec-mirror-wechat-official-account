# Select a Template

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: addwxanewtemplate

Select a template from the public template library to add it to the private template library

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/wxaapi/newtmpl/addtemplate?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.newtmpl.addTemplate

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
    "Example": "ACCESS_TOKEN",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "tid",
    "Type": "string",
    "Required": "Yes",
    "Description": "Template title ID, which can be obtained via the API or by logging into the Mini Program admin console"
  },
  {
    "Parameter": "kidList",
    "Type": "numarray",
    "Required": "Yes",
    "Description": "A list of template keywords combined by the developer. The order of keywords is flexible (e.g., [3,5,4] or [4,5,3]). A maximum of 5 keywords and a minimum of 2 keywords are supported in a combination"
  },
  {
    "Parameter": "sceneDesc",
    "Type": "string",
    "Required": "Yes",
    "Description": "Service scenario description, within 15 characters"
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
    "Description": "Error Message"
  },
  {
    "Parameter": "priTmplId",
    "Type": "string",
    "Description": "The template ID added to the account, which is required for sending Mini Program subscription messages"
  }
]
```

## 4. Notes

1. The template title ID can be obtained via the API or checked in the admin console
2. The combination of keywords must include 2 to 5 keywords
3. The service scenario description is limited to 15 characters

## 5. Code Example

### 5.1 Select a Template

Request Example

``` json
{
  "tid": "401",
  "kidList": [
    1,
    2
  ],
  "sceneDesc": "Test data"
}
```

Response Example

``` json
{
  "errmsg": "ok",
  "errcode": 0,
  "priTmplId": "9Aw5ZV1j9xdWTFEkqCpZ7jWySL7aGN6rQom4gXINfJs"
}
```

### 5.2 Cloud Function call example

Request Example

```js
const cloud = require('wx-server-sdk')
cloud.init({
  env: cloud.DYNAMIC_CURRENT_ENV,
})
exports.main = async (event, context) => {
  try {
    const result = await cloud.openapi({ convertCase: false }).subscribeMessage.addTemplate({
        "tid": '401',
        "kidList": [
          1,
          2
        ],
        "sceneDesc": 'Test data'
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
  "errMsg": "openapi.subscribeMessage.addTemplate:ok",
  "errCode": 0,
  "priTmplId": "9Aw5ZV1j9xdWTFEkqCpZ7jWySL7aGN6rQom4gXINfJs"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "The system is busy. Please wait a moment and try again"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect when obtaining the access_token, or the access_token is invalid. Developers should carefully verify the correctness of the AppSecret or check whether the API is being called for the appropriate Official Account"
  },
  {
    "Error Code": "40400",
    "Error Description": "HTTP request does not comply with specifications (HTTP Bad Request)",
    "Solution": "Fixed by the developer"
  },
  {
    "Error Code": "200001",
    "Error Description": "System error",
    "Solution": "Please try again later"
  },
  {
    "Error Code": "200011",
    "Error Description": "This account has been banned",
    "Solution": "Go to the Official Account Platform to view internal messages to understand the reason for the ban and handle it according to the internal message notifications"
  },
  {
    "Error Code": "200012",
    "Error Description": "The number of private templates has reached the upper limit",
    "Solution": "You can add new templates after deleting existing private templates"
  },
  {
    "Error Code": "200013",
    "Error Description": "This template has been banned",
    "Solution": "Go to the Official Account Platform to view internal messages to understand the reason for the ban and handle it according to the internal message notifications"
  },
  {
    "Error Code": "200014",
    "Error Description": "Incorrect template tid parameter",
    "Solution": "Please check whether tid is null and whether this tid exists"
  },
  {
    "Error Code": "200020",
    "Error Description": "Incorrect keyword list kidList parameter",
    "Solution": "The keywords in kidList do not exist. Please use existing keywords or apply for new keywords"
  },
  {
    "Error Code": "200021",
    "Error Description": "Incorrect scenario description sceneDesc parameter",
    "Solution": "Please check whether sceneDesc is null and whether the format is valid"
  },
  {
    "Error Code": "200022",
    "Error Description": "A template with the same title and keywords already exists",
    "Solution": "Change the title and keywords and try again"
  },
  {
    "Error Code": "200100",
    "Error Description": "Invalid account type",
    "Solution": "Please use a Mini Program account to make the call"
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
