# ID Card Recognition

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: idcardOcr

This API provides OCR recognition for the front and back sides of ID cards.

This is a backend API. Based on your business load, you can use it in conjunction with features such as camera capture and album selection in Mini Program to complete the process of capturing, uploading, recognizing, and retrieving information from ID card photos. It is suitable for business scenarios that require collecting photo or text information from physical cards or certificates, such as ID cards and bank cards.

Certified Subscription Accounts, Service Accounts, Enterprise Accounts, and Mini Program can call this API directly. The limit is 100 calls per day. For higher quotas, please purchase additional capacity on the [Service Platform](https://fuwu.weixin.qq.com/service/detail/000ce4cec24ca026d37900ed551415).

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cv/ocr/idcard?access_token=ACCESS_TOCKEN&img_url=ENCODE_URL
```

### Cloud Call

- Call Method: ocr.idcard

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
    "Description": "URL of the image to be detected. If this is provided, the \u0000INLINECODE_1\u0000 parameter is not required."
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "img",
    "Type": "formdata",
    "Required": "No",
    "Description": "Media file identifier in form-data, including information such as filename, filelength, and content-type. If this is provided, \u0000INLINECODE_3\u0000 is not required."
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
    "Parameter": "type",
    "Type": "string",
    "Description": "Front or Back Side, Front / Back"
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Description": "Returned for front side, Name"
  },
  {
    "Parameter": "id",
    "Type": "string",
    "Description": "Returned for front side, ID Number"
  },
  {
    "Parameter": "valid_date",
    "Type": "string",
    "Description": "Returned for back side, Validity Period"
  },
  {
    "Parameter": "addr",
    "Type": "string",
    "Description": "Returned for front side, Address"
  },
  {
    "Parameter": "gender",
    "Type": "string",
    "Description": "Returned for front side, Gender"
  },
  {
    "Parameter": "nationality",
    "Type": "string",
    "Description": "Returned for front side, Ethnicity"
  }
]
```

## 4. Notes

1. Images can be uploaded in real time using the `img` parameter, or the image URL can be provided using the `img_url` parameter for WeChat to download and recognize.
2. File size limit: Less than 2MB

## 5. Code Example

Request Example

``` json
curl -F ‘img=@test.jpg’“https://api.weixin.qq.com/cv/ocr/idcard?type=photo&access_token=ACCESS_TOCKEN”
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "type": "Front",
  "name": "Zhang San",
  "id": "123456789012345678",
  "addr": "XXX, Guangzhou City, Guangdong Province",
  "gender": "Male",
  "nationality": "Han"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System Error"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret is incorrect when obtaining access_token, or access_token is invalid. Please carefully verify the correctness of the AppSecret, or check whether you are calling the API for the correct Official Account."
  },
  {
    "Error Code": "101000",
    "Error Description": "invalid image url",
    "Solution": "Invalid Image URL"
  },
  {
    "Error Code": "101001",
    "Error Description": "certificate not found",
    "Solution": "No document detected"
  },
  {
    "Error Code": "101002",
    "Error Description": "decode image failed",
    "Solution": "Image size exceeds the limit: resp_type = 0: 2MB, resp_type = 1: 10MB"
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
