# Simulate Query Receivables Information

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: nontaxmockqueryfee

This API allows developers to debug the encryption/decryption and basic logic of the receivables information query API before integration testing. If `version` is 1, two notifications will be triggered to verify the correctness of encryption/decryption and signature validation. Calling this API triggers the WeChat backend to send test data for receivables information to the specified `url`.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/nontax/mockqueryfee?access_token=ACCESS_TOKEN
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
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md)"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "appid",
    "Type": "string",
    "Required": "Yes",
    "Description": "appid"
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Required": "Yes",
    "Description": "URL to receive notifications"
  },
  {
    "Parameter": "version",
    "Type": "number",
    "Required": "Yes",
    "Description": "Protocol version number, default is 1"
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
    "Description": "Return code description"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "appid:"wxxxxxxx",
  "url": "https://",
  "version": 1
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
    "Solution": "The \u0000INLINECODE_5\u0000 is invalid or not the latest obtained \u0000INLINECODE_6\u0000. Please verify the validity of the \u0000INLINECODE_7\u0000."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "Certified Only",
    "Official Account": "Certified Only",
    "Service Account": "Certified Only"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
