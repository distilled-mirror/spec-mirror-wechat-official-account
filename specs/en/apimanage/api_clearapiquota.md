# Reset the specified API call limit

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: clearApiQuota

This interface uses access_token to reset the daily call limit for a specific API

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/openapi/quota/clear?access_token=ACCESS_TOKEN
```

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
    "Example": "ACCESS_TOKEN",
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
    "Example": "/channels/ec/basics/info/get",
    "Description": "The request address for the API. The cgi_path must start with \"/channels/ec/\", without the prefix \"https://api.weixin.qq.com\" or missing the \"/\"."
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
    "Example": "0",
    "Description": "Error code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Example": "ok",
    "Description": "Error message"
  }
]
```

## 4. Notes

- Can be used to reset interfaces for Mini Programs, official accounts, WeChat stores, and other WeChat development ecosystem services. The cgi_path must start with "/", for example, "/channels/ec/".
- If a third-party service provider is clearing the quota, [authorizer_access_token](/doc/oplatform/developers/dev/AuthorizerAccessToken.en.md) must be used.
- Each account has a total of 50 quota reset attempts per month. Each reset consumes one attempt.
- Due to differences in metric calculation methods or statistical timing, there may be slight discrepancies in real-time call volume data, generally within 1%.

## 5. Code Example

Request Example

``` json
{
  "cgi_path":"/channels/ec/basics/info/get"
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
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or not the latest obtained access_token. Developers should verify the validity of the access_token."
  },
  {
    "Error Code": "41001",
    "Error Description": "access_token missing",
    "Solution": "The access_token parameter is missing."
  },
  {
    "Error Code": "42001",
    "Error Description": "access_token expired",
    "Solution": "The access_token has expired. Please check the validity period of the access_token. For detailed information on the access_token mechanism, refer to Basic Support - Obtaining Access_token."
  },
  {
    "Error Code": "44002",
    "Error Description": "empty post data",
    "Solution": "The POST data packet is empty. The post request body parameter cannot be empty."
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "Exceeded the daily API call limit."
  },
  {
    "Error Code": "50002",
    "Error Description": "user limited",
    "Solution": "User restrictions: The user account may be frozen or deleted."
  },
  {
    "Error Code": "76021",
    "Error Description": "cgi_path not found, please check",
    "Solution": "Incorrect cgi_path was entered."
  },
  {
    "Error Code": "76022",
    "Error Description": "could not use this cgi_path，no permission",
    "Solution": "The token used for the current API call does not match the account to which the API belongs. For details, see the notes section."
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
