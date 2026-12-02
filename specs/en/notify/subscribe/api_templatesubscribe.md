# Send One-Time Subscription Message

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: templateSubscribe

Push subscription template messages to authorized WeChat users

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/message/template/subscribe?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 7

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
    "Parameter": "touser",
    "Type": "string",
    "Required": "Yes",
    "Example": "OPENID",
    "Description": "OpenID of the user receiving the message"
  },
  {
    "Parameter": "template_id",
    "Type": "string",
    "Required": "Yes",
    "Example": "TEMPLATE_ID",
    "Description": "Subscription message template ID"
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Required": "No",
    "Example": "https://example.com",
    "Description": "Click-through link for the message (ICP filing required)"
  },
  {
    "Parameter": "miniprogram",
    "Type": "object",
    "Required": "No",
    "Example": "-",
    "Description": "Mini Program configuration"
  },
  {
    "Parameter": "scene",
    "Type": "string",
    "Required": "Yes",
    "Example": "1000",
    "Description": "Subscription scene value"
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Required": "Yes",
    "Example": "Subscription Notification",
    "Description": "Message title (within 15 characters)"
  },
  {
    "Parameter": "data",
    "Type": "object",
    "Required": "Yes",
    "Example": "-",
    "Description": "Message content"
  }
]
```

### Body.miniprogram `Object Payload`

Mini Program configuration

```json
[
  {
    "Parameter": "appid",
    "Type": "string",
    "Required": "Yes",
    "Example": "xiaochengxuappid12345",
    "Description": "Mini Program AppID"
  },
  {
    "Parameter": "pagepath",
    "Type": "string",
    "Required": "Yes",
    "Example": "index?foo=bar",
    "Description": "Mini Program page path"
  }
]
```

### Body.data `Object Payload`

Message content

```json
[
  {
    "Parameter": "content",
    "Type": "object",
    "Required": "No",
    "Description": "Content information"
  }
]
```

### Body.data.content `Object Payload`

Content information

```json
[
  {
    "Parameter": "value",
    "Type": "string",
    "Required": "No",
    "Example": "Hello!",
    "Description": "Message text (within 200 characters)"
  },
  {
    "Parameter": "color",
    "Type": "string",
    "Required": "No",
    "Example": "#FF0000",
    "Description": "Font color"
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

1. Both `url` and `miniprogram` are optional fields. If neither is provided, the template will have no redirect. If both are provided, it will redirect to Mini Program with priority.
2. If the user has followed the official account, the message is delivered to the official account conversation; otherwise, it is delivered to Service Notifications.

## 5. Code Example

Request Example

``` json
{
  "touser": "OPENID",
  "template_id": "TEMPLATE_ID",
  "miniprogram":{
    "appid":"xiaochengxuappid12345",
    "pagepath":"index?foo=bar"    
  },
  "scene": "1000",
  "title": "Subscription Notification",
  "data": {
    "content": {
      "value": "Hello!",
      "color": "#FF0000"
    }
  }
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
    "Solution": "System is busy. Developers should try again later."
  },
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect when obtaining the access_token, or the access_token is invalid. Developers should verify the correctness of the AppSecret or check if the API is being called for the correct official account."
  },
  {
    "Error Code": "40003",
    "Error Description": "invalid openid",
    "Solution": "Invalid OpenID. Developers should confirm whether the user (this OpenID) has followed the official account, or if it belongs to another official account."
  },
  {
    "Error Code": "40013",
    "Error Description": "invalid appid",
    "Solution": "Invalid AppID"
  },
  {
    "Error Code": "40037",
    "Error Description": "invalid template_id",
    "Solution": "Invalid template ID"
  },
  {
    "Error Code": "40062",
    "Error Description": "invalid title size",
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
    "Service Account": "Certified Only",
    "Mobile App": "✔"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
