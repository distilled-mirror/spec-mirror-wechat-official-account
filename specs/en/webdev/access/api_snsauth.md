# Check User Authorization Credential

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: snsAuth

Check whether the authorization credential (access_token) is valid

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/sns/auth?access_token=ACCESS_TOKEN&openid=OPENID
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API does not support third-party platform calls.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Example": "ACCESS_TOKEN",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md)"
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Required": "Yes",
    "Example": "OPENID",
    "Description": "Unique identifier of the user"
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
    "Parameter": "errcode",
    "Type": "number",
    "Description": "Error Code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error Description"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

### 5.1 Valid Credential

Request Example

``` bash
https://api.weixin.qq.com/sns/auth?access_token=ACCESS_TOKEN&openid=OPENID
```

Response Example

``` json
{ 
  "errcode":0,
  "errmsg":"ok"
}
```

### 5.2 Invalid Credential

Request Example

``` bash
https://api.weixin.qq.com/sns/auth?access_token=ACCESS_TOKEN&openid=OPENID
```

Response Example

``` json
{
  "errcode":40003,
  "errmsg":"invalid openid"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40003",
    "Error Description": "invalid openid",
    "Solution": "Invalid OpenID. Please verify whether the user with this OpenID has followed the Official Account, or whether the OpenID belongs to a different Official Account"
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Service Account": "Certified Only",
    "Mobile App": "✔",
    "Website App": "✔"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
