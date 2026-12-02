# Convert Short URL Key to Long Info

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: fetchShorten

Developers can convert long information (up to 4KB) into a short URL key using GenShorten, and then retrieve the long information from the short URL key using FetchShorten.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/shorten/fetch?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.shorten.fetch

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 3, 17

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
    "Parameter": "short_key",
    "Type": "string",
    "Required": "Yes",
    "Example": "iTqRJFSEqk9RvPk",
    "Description": "Short key"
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
  },
  {
    "Parameter": "long_data",
    "Type": "string",
    "Description": "Long information"
  },
  {
    "Parameter": "create_time",
    "Type": "timestamp",
    "Description": "Creation timestamp"
  },
  {
    "Parameter": "expire_seconds",
    "Type": "number",
    "Description": "Remaining seconds until expiration"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "short_key": "iTqRJFSEqk9RvPk"
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "long_data": "loooooong data",
  "create_time": 1611047541,
  "expire_seconds": 86300
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System is busy. Please try again later, developers."
  },
  {
    "Error Code": "44002",
    "Error Description": "empty post data",
    "Solution": "The POST data packet is empty. The body parameters for a POST request cannot be empty."
  },
  {
    "Error Code": "47001",
    "Error Description": "data format error",
    "Solution": "Error in parsing JSON/XML content; missing parameters in the POST data; check and correct, then retry."
  },
  {
    "Error Code": "47003",
    "Error Description": "argument invalid!",
    "Solution": "Template parameters are inaccurate, possibly empty or not meeting the rules. The errmsg will indicate which specific field has the error."
  },
  {
    "Error Code": "9410012",
    "Error Description": "short_key does not exist, is expired, or does not belong to this account.",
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
    "Service Account": "Certified Only",
    "Mini Game": "✔"
  }
]
```

- ✔：This account type can call this API。
- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
