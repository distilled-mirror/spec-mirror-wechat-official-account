# WeChat Translation

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: translateContent

This API is used for translating text content.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/media/voice/translatecontent?access_token=ACCESS_TOKEN&lfrom=zh_CN&lto=en_US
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
    "Parameter": "lfrom",
    "Type": "string",
    "Required": "Yes",
    "Example": "zh_CN",
    "Description": "Source language, zh_CN or en_US"
  },
  {
    "Parameter": "lto",
    "Type": "string",
    "Required": "Yes",
    "Example": "en_US",
    "Description": "Target language, zh_CN or en_US"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "content",
    "Type": "string",
    "Required": "Yes",
    "Description": "Source content (UTF-8 encoded, maximum 600 bytes)"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "from_content",
    "Type": "string",
    "Description": "Original content"
  },
  {
    "Parameter": "to_content",
    "Type": "string",
    "Description": "Translated content"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
https://api.weixin.qq.com/cgi-bin/media/voice/translatecontent?access_token=ACCESS_TOKEN&lfrom=xxx&lto=xxx
```

Response Example

``` json
{
  "from_content": "Hello",
  "to_content": "Hello"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect when obtaining the access_token, or the access_token is invalid. Developers should verify the accuracy of the AppSecret or ensure they are calling the API for the correct Official Account."
  },
  {
    "Error Code": "40035",
    "Error Description": "invalid args size",
    "Solution": "Invalid parameter"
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
    "Mobile App": "✔"
  }
]
```

- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
