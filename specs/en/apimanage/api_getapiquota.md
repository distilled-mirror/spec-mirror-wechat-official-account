# Query API Call Quota

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getApiQuota

This interface is used to query the daily call quota, number of calls, and frequency limits for server-side APIs.
Applicable account types: Official Accounts/Service Accounts/ Mini Program /Mini Games/WeChat Stores/Shopping Assistant/Video Account Assistant/Affiliate Marketing Agencies/Mobile Apps/Web Apps/Multi-Platform Apps/Third-Party Platforms, etc.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/openapi/quota/get?access_token=ACCESS_TOKEN
```

> **Encryption Support:** This API supports secondary encryption and signature for service communication, which can effectively prevent data tampering and leakage. [View Details](/miniprogram/dev/server/getting_started/api_signature.en.md)

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms to call using [component_access_token](/doc/oplatform/developers/dev/ComponentAccessToken.en.md), and also supports calling on behalf of Merchant call.

- After the service provider obtains any permission set authorization, it can use [authorizer_access_token](/doc/oplatform/developers/dev/AuthorizerAccessToken.en.md) to call on behalf of Merchant, for details please refer to [Third-party Call](/doc/oplatform/Third-party_Platforms/2.0/Before_Develop/call_interface.en.md) documentation.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md), [component_access_token](/doc/oplatform/openApi/ticket-token/api_getcomponentaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "cgi_path",
    "Type": "string",
    "Required": "Yes",
    "Description": "The request URL for the API, such as \"/cgi-bin/message/custom/send\". Do not include the “https://api.weixin.qq.com” prefix, and ensure the “/” is present; otherwise, error code 76003 will occur."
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
    "Description": "Response code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error message"
  },
  {
    "Parameter": "quota",
    "Type": "object",
    "Description": "Quota details"
  },
  {
    "Parameter": "rate_limit",
    "Type": "object",
    "Description": "Regular call frequency limit"
  },
  {
    "Parameter": "component_rate_limit",
    "Type": "object",
    "Description": "Authorized call frequency limit"
  }
]
```

### Res.quota `Object Payload`

Quota details

```json
[
  {
    "Parameter": "daily_limit",
    "Type": "number",
    "Description": "Number of times the account can call this API on the current day"
  },
  {
    "Parameter": "used",
    "Type": "number",
    "Description": "Number of times already called on the current day"
  },
  {
    "Parameter": "remain",
    "Type": "number",
    "Description": "Remaining number of calls available for the day"
  }
]
```

### Res.rate_limit `Object Payload`

Regular call frequency limit

```json
[
  {
    "Parameter": "call_count",
    "Type": "number",
    "Description": "Total number of calls allowed within a period, in units of times"
  },
  {
    "Parameter": "refresh_second",
    "Type": "number",
    "Description": "Update interval, in seconds"
  }
]
```

### Res.component_rate_limit `Object Payload`

Authorized call frequency limit

```json
[
  {
    "Parameter": "call_count",
    "Type": "number",
    "Description": "Total number of calls allowed within a period, in units of times"
  },
  {
    "Parameter": "refresh_second",
    "Type": "number",
    "Description": "Update interval, in seconds"
  }
]
```

## 4. Notes

1. If the API being queried belongs to an Official Account, the **Official Account’s** access_token is required; if it belongs to Mini Program, the ** Mini Program ’s** access_token (api_token) is needed; if it belongs to a third-party platform, the [third-party platform’s component_access_token](/doc/oplatform/openApi/ticket-token/api_getcomponentaccesstoken.en.md) is required, and so on.

2. If the API is from a third-party platform but is used for Official Accounts/ Mini Program, the third-party platform’s [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md) must be used.

3. Each API has a limit on the number of calls, so developers should use these APIs responsibly.

4. Interfaces of the type “/xxx/sns/xxx” do not support this query and will result in error code 76022.

5. If the API documentation specifies special quota amounts or logic, those details shall take precedence over general rules.

## 5. Code Example

Request Example

```json
{
  "cgi_path": "/wxa/gettemplatedraftlist"
}
```

Response Example

```json
{
  "errcode": 0,
  "errmsg": "ok",
  "quota": {
    "daily_limit": 0,
    "used": 0,
    "remain": 0
  }
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "ok"
  },
  {
    "Error Code": "76021",
    "Error Description": "cgi_path not found, please check",
    "Solution": "The *cgi_path* value is incorrect."
  },
  {
    "Error Code": "76022",
    "Error Description": "could not use this cgi_path，no permission",
    "Solution": "The token used in the current API call does not match the account associated with the API. For details, please refer to the notes section."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "✔",
    "Official Account": "✔",
    "Service Account": "✔",
    "Mini Game": "✔",
    "WeChat Shop": "✔",
    "Alliance Agency": "✔",
    "Influencer": "✔",
    "Shop Supplier": "✔",
    "Third-party Platform": "〇",
    "Mobile App": "✔",
    "Website App": "✔",
    "Channels Window": "✔",
    "Multi-platform App": "✔"
  }
]
```

- ✔：This account type can call this API。
- 〇：Third-party platforms can use [component_access_token](/doc/oplatform/developers/dev/ComponentAccessToken.en.md) to call. For calling on behalf of Merchant, please refer to the Call Method section。
