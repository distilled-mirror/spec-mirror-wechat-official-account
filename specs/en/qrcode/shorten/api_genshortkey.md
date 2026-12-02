# Convert Long Data to Short Key

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: genShortKey

Short Key Hosting works similarly to the Short URL API. Developers can use GenShorten to convert long data up to 4KB into a Short Key, and then use FetchShorten to restore the Short Key back to the original long data.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/shorten/gen?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.shorten.gen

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
    "Parameter": "long_data",
    "Type": "string",
    "Required": "Yes",
    "Description": "The long data to be converted, not exceeding 4KB."
  },
  {
    "Parameter": "expire_seconds",
    "Type": "number",
    "Required": "Yes",
    "Description": "Expiration duration in seconds. The maximum value is 2592000 (i.e., 30 days). The default value is 2592000."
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
    "Parameter": "short_key",
    "Type": "string",
    "Description": "Short Key, 15 bytes, base62 encoded (0-9/a-z/A-Z)"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "long_data": "loooooong data",
  "expire_seconds": 86400
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "short_key": "iTqRJFSEqk9RvPk"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "System error",
    "Solution": ""
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect when obtaining the access_token, or the access_token is invalid. Please verify the correctness of the AppSecret, or check if the interface is being called for the correct Official Account."
  },
  {
    "Error Code": "44002",
    "Error Description": "empty post data",
    "Solution": "The POST data packet is empty. The body parameters of the POST request cannot be empty."
  },
  {
    "Error Code": "47001",
    "Error Description": "data format error",
    "Solution": "Error parsing JSON/XML content; missing parameters in POST data; parameters must be written as a JSON string in the POST request body. Please check and correct before retrying."
  },
  {
    "Error Code": "47003",
    "Error Description": "Parameter error",
    "Solution": "long_data is not provided"
  },
  {
    "Error Code": "9410010",
    "Error Description": "The length of long_data exceeds the limit",
    "Solution": "The storage content exceeds the length limit (4KB)"
  },
  {
    "Error Code": "9410011",
    "Error Description": "expire_seconds exceeds the limit",
    "Solution": "The storage duration exceeds the limit (30 days)"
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
