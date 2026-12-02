# Get List of Unassigned Conversations

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getwaitcase

This API is used to retrieve the list of customer conversations that are not currently being handled.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/customservice/kfsession/getwaitcase?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 1, 6, 100-101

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
    "Parameter": "count",
    "Type": "number",
    "Description": "Number of unassigned conversations"
  },
  {
    "Parameter": "waitcaselist",
    "Type": "objarray",
    "Description": "List of unassigned conversations. A maximum of 100 records are returned, ordered by the time of customer arrival."
  }
]
```

">

### Res.waitcaselist(Array) `Object Payload`

List of unassigned conversations. A maximum of 100 records are returned, ordered by the time of customer arrival.

```json
[
  {
    "Parameter": "latest_time",
    "Type": "number",
    "Description": "The timestamp of the user's last message."
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Description": "The user's OpenID."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{}
```

Response Example

``` json
{
  "count": 150,
  "waitcaselist": [
    {
      "latest_time": 123456789,
      "openid": "OPENID"
    }
  ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "ok or in a normal state",
    "Solution": "\"ok\" indicates a transition from an abnormal state to a normal state. \"in a normal state\" indicates that the system was already in a normal state."
  },
  {
    "Error Code": "65400",
    "Error Description": "please enable new custom service or wait for a while if you have enabled",
    "Solution": "The API is unavailable. This means the new version of the customer service feature has not been enabled or upgraded."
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
