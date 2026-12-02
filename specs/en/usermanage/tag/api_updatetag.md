# Edit Tag

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: updateTag

This API is used to modify the information of an existing tag.

Developers can use the relevant APIs for user tag management to perform operations such as creating, querying, modifying, and deleting tags for the Official Account, as well as adding tags to users and removing tags.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/tags/update?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.tags.update

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 2, 100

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
    "Parameter": "tag",
    "Type": "object",
    "Required": "Yes",
    "Description": "Tag information"
  }
]
```

### Body.tag `Object Payload`

Tag information

```json
[
  {
    "Parameter": "id",
    "Type": "number",
    "Required": "Yes",
    "Description": "Tag ID, assigned by WeChat"
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Required": "Yes",
    "Description": "The modified tag name, encoded in UTF-8"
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
  "tag":{
    "id" : 134
  }
} 
```

Response Example

``` json
{
  "errcode":0,
  "errmsg":"ok"
} 
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System is busy. Please try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "access_token is invalid or not the latest obtained access_token. Please verify the validity of the access_token."
  },
  {
    "Error Code": "41001",
    "Error Description": "access_token missing",
    "Solution": "access_token parameter is missing"
  },
  {
    "Error Code": "42001",
    "Error Description": "access_token expired",
    "Solution": "access_token has expired. Please check the validity period of the access_token. Refer to \"Basic Support - Obtain access_token\" for detailed instructions on the access_token mechanism."
  },
  {
    "Error Code": "44002",
    "Error Description": "empty post data",
    "Solution": "Parameters are empty"
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "Daily API call limit exceeded"
  },
  {
    "Error Code": "45058",
    "Error Description": "can't modify sys tag",
    "Solution": "Modifying system tags is prohibited"
  },
  {
    "Error Code": "45157",
    "Error Description": "invalid tag name",
    "Solution": "Check the tag name"
  },
  {
    "Error Code": "45158",
    "Error Description": "tag name too long",
    "Solution": "Reduce the length of the tag name"
  },
  {
    "Error Code": "47001",
    "Error Description": "post data format error",
    "Solution": "Incorrect parameter format"
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "API feature is not authorized. Please ensure that the Official Account/Service Account has obtained this API permission. You can check API permissions on the \"Platform Website - Developer Center\" page."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "Certified Only",
    "Service Account": "Certified Only"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
