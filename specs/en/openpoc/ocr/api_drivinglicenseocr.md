# Driving License Recognition

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: drivinglicenseocr

This API is used for driving license recognition.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cv/ocr/drivinglicense?access_token=ACCESS_TOCKEN&img_url=ENCODE_URL
```

### Cloud Call

- Call Method: ocr.driverLicense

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
    "Description": "The media file identifier in form-data, including filename, filelength, content-type, etc. If this is provided, the \u0000INLINECODE_3\u0000 is not required."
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
    "Parameter": "id_num",
    "Type": "string",
    "Description": "License Number"
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Description": "Name"
  },
  {
    "Parameter": "sex",
    "Type": "string",
    "Description": "Gender"
  },
  {
    "Parameter": "address",
    "Type": "string",
    "Description": "Address"
  },
  {
    "Parameter": "birth_date",
    "Type": "string",
    "Description": "Date of Birth"
  },
  {
    "Parameter": "issue_date",
    "Type": "string",
    "Description": "First Issue Date"
  },
  {
    "Parameter": "car_class",
    "Type": "string",
    "Description": "Vehicle Class"
  },
  {
    "Parameter": "valid_from",
    "Type": "string",
    "Description": "Effective Date From"
  },
  {
    "Parameter": "valid_to",
    "Type": "string",
    "Description": "Effective Date To"
  },
  {
    "Parameter": "official_seal",
    "Type": "string",
    "Description": "Seal Text"
  }
]
```

## 4. Notes

- Certified Subscribed Accounts, Service Accounts, Enterprise Accounts, and Mini Program can call this API directly, with a limit of 100 calls per day.
- Usage Tips: This is a backend API. Based on your business needs, you can combine it with features such as photo capture and album selection in Mini Program to complete the process of collecting, uploading, recognizing, and returning ID card photo information. This is suitable for business scenarios requiring the collection of photo or text information from physical cards or certificates, such as ID cards and bank cards.
- Image Description: File size limit: Less than 2 MB
- Images can be uploaded in real-time using the `img` parameter, or an image URL can be provided using the `img_url` parameter, allowing the WeChat backend to download and recognize the image. The `type` has two types.

## 5. Code Example

### 5.1 Upload File Request

Request Example

``` bash
curl -F 'img=@test.jpg' 'https://api.weixin.qq.com/cv/ocr/drivinglicense?access_token=ACCESS_TOCKEN'
```

Response Example

``` json
{
    "errcode": 0,
    "errmsg": "ok",
    "id_num": "660601xxxxxxxx1234", //License Number
    "name": "Zhang San", //Name
    "sex": "Male", //Gender
    "nationality": "China", //Nationality
    "address": "No. xxxxx, Dongguan, Guangdong Province", //Address
    "birth_date": "1990-12-21", //Date of Birth
    "issue_date": "2012-12-21", //First Issue Date
    "car_class": "C1", //Vehicle Class
    "valid_from": "2018-07-06", //Effective Date From
    "valid_to": "2020-07-01", //Effective Date To
    "official_seal": "Traffic Management Bureau of Public Security Bureau of xx City" //Seal Text
}
```

### 5.2 Upload URL Request

Request Example

``` bash
curl https://api.weixin.qq.com/cv/ocr/drivinglicense?img_url=ENCODE_URL&access_token=ACCESS_TOCKEN
```

Response Example

``` json
{
    "errcode": 0,
    "errmsg": "ok",
    "id_num": "660601xxxxxxxx1234", //License Number
    "name": "Zhang San", //Name
    "sex": "Male", //Gender
    "nationality": "China", //Nationality
    "address": "No. xxxxx, Dongguan, Guangdong Province", //Address
    "birth_date": "1990-12-21", //Date of Birth
    "issue_date": "2012-12-21", //First Issue Date
    "car_class": "C1", //Vehicle Class
    "valid_from": "2018-07-06", //Effective Date From
    "valid_to": "2020-07-01", //Effective Date To
    "official_seal": "Traffic Management Bureau of Public Security Bureau of xx City" //Seal Text
}
```

### 5.3 Cloud Function Call Example

Request Example

``` js
const cloud = require('wx-server-sdk')
cloud.init({
  env: cloud.DYNAMIC_CURRENT_ENV,
})
exports.main = async (event, context) => {
  try {
    const result = await cloud.openapi.ocr.driverLicense({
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
  "errcode": 0,
  "errmsg": "ok",
  "id_num": "660601xxxxxxxx1234",
  "name": "Zhang San",
  "sex": "Male",
  "nationality": "China",
  "address": "No. xxxxx, Dongguan, Guangdong Province",
  "birthDate": "1990-12-21",
  "issueDate": "2012-12-21",
  "carClass": "C1",
  "validFrom": "2018-07-06",
  "validTo": "2020-07-01",
  "officialSeal": "Traffic Management Bureau of Public Security Bureau of xx City"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "The system is busy. Developers are advised to try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Incorrect AppSecret when obtaining access_token, or the access_token is invalid. Developers are advised to carefully verify the correctness of the AppSecret or check if they are calling the API for the appropriate Official Account."
  },
  {
    "Error Code": "101000",
    "Error Description": "invalid image url",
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
