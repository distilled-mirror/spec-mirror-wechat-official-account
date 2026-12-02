# Querying RID Information

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getRidInfo

This interface is used to query the detailed information of an RID returned due to an error when calling a server-side interface, helping developers efficiently locate issues.

The account types that can use this interface include: Official Accounts, Service Accounts, Mini Programs, Mini Games, WeChat Stores, Shopping Assistants, Video Account Assistants, Alliance Shopping Agencies, Mobile Applications, Web Applications, Multi-platform Applications, and Third-party Platforms.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/openapi/rid/get?access_token=ACCESS_TOKEN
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
    "Parameter": "rid",
    "Type": "string",
    "Required": "Yes",
    "Description": "The RID returned due to an error when calling the interface."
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
    "Description": "Return code."
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error message."
  },
  {
    "Parameter": "request",
    "Type": "object",
    "Description": "Request details corresponding to the RID."
  }
]
```

### Res.request `Object Payload`

Request details corresponding to the RID.

```json
[
  {
    "Parameter": "invoke_time",
    "Type": "number",
    "Description": "Timestamp when the request was initiated."
  },
  {
    "Parameter": "cost_in_ms",
    "Type": "number",
    "Description": "Millisecond-level request duration."
  },
  {
    "Parameter": "request_url",
    "Type": "string",
    "Description": "URL parameters of the request."
  },
  {
    "Parameter": "request_body",
    "Type": "string",
    "Description": "Request parameters for POST requests."
  },
  {
    "Parameter": "response_body",
    "Type": "string",
    "Description": "Parameters returned by the interface request."
  },
  {
    "Parameter": "client_ip",
    "Type": "string",
    "Description": "Client IP address of the interface request."
  }
]
```

## 4. Notes

1. Since querying RID information is a private developer action, it is only supported for queries using the same account. For example, if rid=1111 indicates an error occurred when Mini Program Account A called a certain interface, then Account A’s access_token must be used to query the details of rid=1111. Using another account’s credentials will result in an error with code xxx. The same applies to interfaces for Official Accounts and Third-party Platform accounts.

2. If a third-party service provider is querying the RID returned by an API on behalf of an Official Account, Service Account, Mini Program, Mini Game, WeChat Store, Shopping Assistant, or Video Account Assistant, then the [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md) of the same account should be used for the query.

3. The validity period of a RID is only 7 days, meaning only RIDs from the past 7 days can be queried. Querying RIDs older than 7 days will result in an error with code 76001.

4. Interfaces of the format “/xxx/sns/xxx” do not support this query and will result in an error with code 76022.

## 5. Code Example

Request Example

```json
{
  "rid": "61725984-6126f6f9-040f19c4"
}
```

Response Example

```json
{
  "errcode": 0,
  "errmsg": "ok",
  "request": {
    "invoke_time": 1635156704,
    "cost_in_ms": 30,
    "request_url": "access_token=50_Im7xxxx",
    "request_body": "",
    "response_body": "{\"errcode\":45009,\"errmsg\":\"reach max api daily quota limit rid: 617682e0-09059ac5-34a8e2ea\"}",
    "client_ip": "113.xx.70.51"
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
    "Error Code": "76001",
    "Error Description": "rid not found",
    "Solution": "The RID does not exist."
  },
  {
    "Error Code": "76002",
    "Error Description": "rid is error",
    "Solution": "The RID is empty or has an invalid format."
  },
  {
    "Error Code": "76003",
    "Error Description": "could not query this rid,no permission",
    "Solution": "The current account does not have permission to query this RID; it was generated by another account’s call."
  },
  {
    "Error Code": "76004",
    "Error Description": "rid time is error",
    "Solution": "The RID has expired. Only RIDs within the last 7 days are supported."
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
