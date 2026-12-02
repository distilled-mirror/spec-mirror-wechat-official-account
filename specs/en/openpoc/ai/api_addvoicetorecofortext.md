# Upload Audio File

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: addVoiceTorecoForText

This API is used to upload an audio file for speech-to-text recognition.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/media/voice/addvoicetorecofortext?access_token=ACCESS_TOKEN&format=mp3&voice_id=xxxxxx&lang=zh_CN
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
    "Parameter": "format",
    "Type": "string",
    "Required": "Yes",
    "Example": "mp3",
    "Description": "File format (supports only mp3, 16k, mono, max 1MB)"
  },
  {
    "Parameter": "voice_id",
    "Type": "string",
    "Required": "Yes",
    "Example": "xxxxxx",
    "Description": "Unique identifier of the audio"
  },
  {
    "Parameter": "lang",
    "Type": "string",
    "Required": "No",
    "Example": "zh_CN",
    "Description": "Language, zh_CN or en_US. Default is Chinese."
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "media",
    "Type": "formdata",
    "Required": "Yes",
    "Description": "Audio content"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "errcode",
    "Type": "string",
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

No special notes for this API

## 5. Code Example

Request Example

``` json
https://api.weixin.qq.com/cgi-bin/media/voice/addvoicetorecofortext?access_token=ACCESS_TOKEN&format=&voice_id=xxxxxx&lang=zh_CN
```

Response Example

``` json
{
  "errmsg": "ok",
  "errcode": "0"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "The system is busy. Please try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect when obtaining the access_token, or the access_token is invalid. Please verify the correctness of the AppSecret or ensure you are calling the API for the correct Official Account."
  },
  {
    "Error Code": "40010",
    "Error Description": "invalid voice size",
    "Solution": "Invalid audio file size"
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
