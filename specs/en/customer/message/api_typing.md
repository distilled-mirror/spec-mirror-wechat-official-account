# Customer Service Input Status

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: typing

This API is used to set the customer service input status.

See [Customer Service Message Input Status](/miniprogram/dev/framework/open-ability/customer-message/typing.en.md) for details on Mini Program usage.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/message/custom/typing?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: customerServiceMessage.setTyping

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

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
    "Parameter": "touser",
    "Type": "string",
    "Required": "Yes",
    "Description": "User's OpenID"
  },
  {
    "Parameter": "command",
    "Type": "string",
    "Required": "Yes",
    "Description": "Command. Typing indicates setting the \"typing\" status for the user; CancelTyping indicates canceling the \"typing\" status for the user."
  },
  {
    "Parameter": "businessid",
    "Type": "string",
    "Required": "No",
    "Description": "Sub-account Merchant ID. Not required for standard accounts."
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

### Note

- When invoked by Official Accounts or Service Accounts, the request URL is: `POST https://api.weixin.qq.com/cgi-bin/message/custom/typing?access_token=ACCESS_TOKEN`
- When invoked by Mini Program and Mini Games, the request URL is: `POST https://api.weixin.qq.com/cgi-bin/message/custom/business/typing?access_token=ACCESS_TOKEN `

## 5. Code Example

Request Example

``` json
{ 
  "touser":"OPENID", 
  "command":"Typing"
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
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System is busy. Please try again later"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Incorrect AppSecret when obtaining access_token, or access_token is invalid. Please verify the correctness of the AppSecret, or check whether the API is being called for the correct Official Account.\nEND"
  },
  {
    "Error Code": "40200",
    "Error Description": "invalid account type",
    "Solution": "Account type does not meet the requirements"
  },
  {
    "Error Code": "45072",
    "Error Description": "invalid command",
    "Solution": "Invalid value for the command field"
  },
  {
    "Error Code": "45080",
    "Error Description": "need sending message to user  orrecving message from user in the last 30 seconds before typing",
    "Solution": "To set the input status, there must have been message interaction with the user within the previous 30 seconds"
  },
  {
    "Error Code": "45081",
    "Error Description": "you are already typing",
    "Solution": "Already in input status. Duplicate setting is not allowed"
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
