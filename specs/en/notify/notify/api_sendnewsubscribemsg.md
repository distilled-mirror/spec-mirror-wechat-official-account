# Send Subscription Notification

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: sendNewSubscribeMsg

Send Subscription Notification

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/message/subscribe/bizsend?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: subscribeMessage.bizsend

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 89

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
    "Parameter": "template_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "The ID of the subscription template to be distributed."
  },
  {
    "Parameter": "page",
    "Type": "string",
    "Required": "No",
    "Description": "The page to navigate to after clicking the template card. This field is restricted to pages within the Mini Program. Parameters are supported (example: index?foo=bar). If this field is left blank, the template will not navigate to any page."
  },
  {
    "Parameter": "touser",
    "Type": "string",
    "Required": "Yes",
    "Description": "The openid of the recipient (user)."
  },
  {
    "Parameter": "data",
    "Type": "object",
    "Required": "Yes",
    "Description": "The content of the template. The format is similar to:\n{\n        \"phrase3\": {\n            \"value\": \"Review Passed\"\n        },\n        \"name1\": {\n            \"value\": \"Subscription\"\n        },\n        \"date2\": {\n            \"value\": \"2019-12-25 09:42\"\n        }\n    }"
  },
  {
    "Parameter": "miniprogram_state",
    "Type": "string",
    "Required": "Yes",
    "Description": "The type of Mini Program to navigate to: developer for the development version; trial for the trial version; formal for the official version. The default is the official version."
  },
  {
    "Parameter": "lang",
    "Type": "string",
    "Required": "Yes",
    "Description": "The language type for the \"View in Mini Program \" link. Supported values are zh_CN (Simplified Chinese), en_US (English), zh_HK (Traditional Chinese), and zh_TW (Traditional Chinese). The default is zh_CN."
  }
]
```

### Body.data `Object Payload`

The content of the template. The format is similar to:
{
        "phrase3": {
            "value": "Review Passed"
        },
        "name1": {
            "value": "Subscription"
        },
        "date2": {
            "value": "2019-12-25 09:42"
        }
    }

```json
[
  {
    "Parameter": "thing.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "Thing. Can be a combination of Chinese characters, digits, letters, or symbols. Maximum 20 characters."
  },
  {
    "Parameter": "number.DATA",
    "Type": "number",
    "Required": "No",
    "Description": "Number. Digits only. Decimals are allowed. Maximum 32 digits."
  },
  {
    "Parameter": "symbol.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "Symbol. Maximum 5 characters. Common symbols excluding Chinese, English, and digits. No control characters such as line breaks are allowed."
  },
  {
    "Parameter": "character_string.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "String. Can be a combination of digits, letters, or symbols. Maximum 32 characters of digits, letters, or symbols."
  },
  {
    "Parameter": "time.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "Time. 24-hour format (supports + Year/Month/Day). Supports HH:MM:SS or HH:MM. Time ranges are supported; connect two time points with the \"~\" symbol. Example: \"15:01\" or \"September 22, 2014 15:01\"."
  },
  {
    "Parameter": "date.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "Date. Year/Month/Day format (supports + 24-hour format). Time ranges are supported; connect two time points with the '-', '/', or '.' symbols. Example: \"September 22, 2014\" or \"September 22, 2014 15:01\"."
  },
  {
    "Parameter": "amount.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "Amount. One currency symbol + up to 10 pure digits. Decimals are allowed. The suffix \"yuan\" is allowed at the end."
  },
  {
    "Parameter": "phone_number.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "Phone number. Maximum 17 characters. Digits and symbols. Example: +86-0766-66888866."
  },
  {
    "Parameter": "car_number.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "License plate number. Maximum 8 characters. The first and last characters can be Chinese characters; the rest must be letters or digits. Example: Yue A8Z888Gua."
  },
  {
    "Parameter": "name.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "Name. For Chinese names, up to 10 characters. For pure English names, up to 20 letters. For mixed Chinese and English names, it is counted as a Chinese name, up to 10 characters."
  },
  {
    "Parameter": "phrase.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "Chinese characters. Up to 5 pure Chinese characters. Example: In Delivery."
  },
  {
    "Parameter": "letter.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "Letters. Maximum 32 letters."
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
    "Description": "Error Description"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
  {
           "touser":"OPENID",
           "template_id":"ngqIpbwh8bUfcSsECmogfXcV14J0tQlEpBO27izEYtY",
           "page":"http://weixin.qq.com/download",  
           "miniprogram":{
             "appid":"xiaochengxuappid12345",
             "pagepath":"index?foo=bar"
           },
           "client_msg_id":"MSG_000001",
           "data":{

                   "keyword1":{
                       "value":"Chocolate"
                   },
                   "keyword2": {
                       "value":"39.8 Yuan"
                   },
                   "keyword3": {
                       "value":"September 22, 2014"
                   }
           }
       }
```
END

Response Example

``` json
{
  "errcode":0,
  "errmsg":"ok"
}
```

## 6. Error Codes

This API has no special error codes, please refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "Certified Only",
    "Service Account": "Certified Only"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
