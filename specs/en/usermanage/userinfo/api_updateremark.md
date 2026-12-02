# Set User Remark

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: updateRemark

This API is used to set a remark for a specified user. This API is currently only available to WeChat-verified Service Accounts. API call request description.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/user/info/updateremark?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.user.updateRemark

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
    "Parameter": "openid",
    "Type": "string",
    "Required": "Yes",
    "Example": "oDF3iY9ffA-hqb2vVvbr7qxf6A0Q",
    "Description": "User identifier"
  },
  {
    "Parameter": "remark",
    "Type": "string",
    "Required": "Yes",
    "Example": "pangzi",
    "Description": "New remark. The length must be less than 30 bytes."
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
    "Description": "Error message"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

### 5.1 Remark set successfully

Request Example

``` json
{
  "openid": "oDF3iY9ffA-hqb2vVvbr7qxf6A0Q",
  "remark": "pangzi"
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

### 5.2 Failed to set remark

Request Example

``` json
{
  "openid": "oDF3iY9ffA-hqb2vVvbr7qxf6A0Q",
  "remark": "pangzi"
}
```

Response Example

``` json
{
  "errcode": 40013,
  "errmsg": "invalid appid"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System is busy. Developers are advised to retry after a short while."
  },
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Error in AppSecret when obtaining access_token, or access_token is invalid. Developers should carefully verify the correctness of the AppSecret, or check if the API is being called for the appropriate Official Account."
  },
  {
    "Error Code": "40003",
    "Error Description": "invalid openid",
    "Solution": "Invalid OpenID. Developers should confirm whether the OpenID (user) has followed the Official Account, or if the OpenID belongs to another Official Account."
  },
  {
    "Error Code": "40013",
    "Error Description": "invalid appid",
    "Solution": "Invalid AppID"
  },
  {
    "Error Code": "40092",
    "Error Description": "invalid remark name",
    "Solution": "Change to another remark"
  },
  {
    "Error Code": "41001",
    "Error Description": "access_token missing",
    "Solution": "Missing access_token parameter"
  },
  {
    "Error Code": "42001",
    "Error Description": "access_token expired",
    "Solution": "access_token expired. Please check the validity period of access_token. Refer to \"Basic Support - Get access_token\" for detailed mechanism explanations regarding access_token."
  },
  {
    "Error Code": "43002",
    "Error Description": "require POST method",
    "Solution": "Incorrect method call. Please use the POST method."
  },
  {
    "Error Code": "43004",
    "Error Description": "require subscribe",
    "Solution": "The openid has not followed the current account"
  },
  {
    "Error Code": "44002",
    "Error Description": "empty post data",
    "Solution": "Passed parameter is empty"
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "Daily API call limit exceeded"
  },
  {
    "Error Code": "47001",
    "Error Description": "post data format error",
    "Solution": "Parameter format error"
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "API feature not authorized. Please confirm that the Official Account/Service Account has obtained this API. API permissions can be viewed in the \"Official Platform Website - Developer Center\"."
  },
  {
    "Error Code": "61016",
    "Error Description": "function category of API need be confirmed by component",
    "Solution": ""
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
