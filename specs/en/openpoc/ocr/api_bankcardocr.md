# Bank Card Recognition

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: bankcardOcr

This API provides OCR recognition of bank card information.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cv/ocr/bankcard?access_token=ACCESS_TOCKEN&img_url=ENCODE_URL
```

### Cloud Call

- Call Method: ocr.bankcard

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 117

- After the service provider obtains one of the permission set authorizations, it can use [authorizer_access_token](/doc/oplatform/developers/dev/AuthorizerAccessToken.en.md) to call on behalf of Merchant, for details please refer to [Third-party Call](/doc/oplatform/Third-party_Platforms/2.0/Before_Develop/call_interface.en.md) documentation.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Example": "ACCESS_TOCKEN",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  },
  {
    "Parameter": "img_url",
    "Type": "string",
    "Required": "No",
    "Example": "ENCODE_URL",
    "Description": "The URL of the image to be detected. If this is provided, the \u0000INLINECODE_1\u0000 parameter is not required."
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "img",
    "Type": "formdata",
    "Required": "Yes",
    "Description": "The media file identifier in form-data, which includes information such as filename, filelength, and content-type. If this is provided, the \u0000INLINECODE_3\u0000 parameter is not required."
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
    "Description": "Error Code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error Message"
  },
  {
    "Parameter": "number",
    "Type": "string",
    "Description": "Bank Card Number"
  }
]
```

## 4. Notes

- Verified Subscription Accounts, Service Accounts, and Corporate Accounts can call this API directly. The quota is limited to 100 times/day. For higher quotas, please purchase additional capacity on the [WeChat Service Platform](https://fuwu.weixin.qq.com/service/detail/000ce4cec24ca026d37900ed551415).
- **Tips**: This is a backend API. It can be combined with Mini Program features such as camera capture and album selection based on your business requirements to complete the workflow of photo collection, upload, recognition, and information return. This is applicable to business scenarios that require collecting photo or text information from physical cards or certificates, such as ID cards and bank cards.
- **Image Specifications**: File size limit: less than 2MB.
- Images can be uploaded in real-time using the `img` parameter, or the image URL can be passed using the `img_url` parameter for WeChat backend to download and recognize. There are two types for `type`.

## 5. Code Example

### 5.1 CURL Request Example

Request Example

``` bash
curl -F ‘img=@test.jpg’ “https://api.weixin.qq.com/cv/ocr/bankcard?access_token=ACCESS_TOCKEN”
```

Response Example

```json
{
  "errcode": "0",
  "errmsg": "ok",
  "id": "622213XXXXXXXXX"
}
```

### 5.2 Cloud Function Call Example

Request Example

``` js
const cloud = require('wx-server-sdk')
cloud.init({
  env: cloud.DYNAMIC_CURRENT_ENV,
})
exports.main = async (event, context) => {
  try {
    const result = await cloud.openapi.ocr.bankcard({
        "type": 'photo',
        "imgUrl": 'ENCODE_URL'
      })
    return result
  } catch (err) {
    return err
  }
}
```

Response Example

```json
{
  "errcode": "0",
  "errmsg": "ok",
  "id": "622213XXXXXXXXX"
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
    "Solution": "The AppSecret is incorrect when obtaining the access_token, or the access_token is invalid. Developers should carefully verify the correctness of the AppSecret or check if the API is being called for the correct Official Account."
  },
  {
    "Error Code": "101000",
    "Error Description": "invalid image url",
    "Solution": ""
  },
  {
    "Error Code": "101001",
    "Error Description": "certificate not found",
    "Solution": ""
  },
  {
    "Error Code": "101003",
    "Error Description": "not enough market quota",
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
    "Official Account": "Certified Only",
    "Service Account": "Certified Only"
  }
]
```

- ✔：This account type can call this API。
- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
