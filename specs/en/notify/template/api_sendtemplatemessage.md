# Sending Template Messages

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: sendTemplateMessage

This interface is used to send template messages to users.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/message/template/send?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.messageTemplate.send

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 7, 100-101

- After the service provider obtains one of the permission set authorizations, it can use [authorizer_access_token](/doc/oplatform/developers/dev/AuthorizerAccessToken.en.md) to call on behalf of Merchant, for details please refer to [Third-party Call](/doc/oplatform/Third-party_Platforms/2.0/Before_Develop/call_interface.en.md) documentation.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Example": "ACCESS_TOKEN",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "touser",
    "Type": "string",
    "Required": "Yes",
    "Description": "The OpenID of the recipient (user)."
  },
  {
    "Parameter": "template_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "The ID of the subscription template to be sent."
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Required": "No",
    "Description": "Template redirection link (Overseas accounts do not have redirection capabilities. If both url and miniprogram are empty, there is no redirection. If both url and miniprogram are provided, redirection to Mini Program takes precedence.)"
  },
  {
    "Parameter": "miniprogram",
    "Type": "object",
    "Required": "No",
    "Description": "To be filled when redirecting to Mini Program (If both url and miniprogram are empty, there is no redirection. If both page and miniprogram are provided, redirection to Mini Program takes precedence.)"
  },
  {
    "Parameter": "data",
    "Type": "object",
    "Required": "Yes",
    "Description": "Template content. Must be provided in the format specified by the template (see Notes). The format is like { \"key1\": { \"value\": any }, \"key2\": { \"value\": any } }"
  },
  {
    "Parameter": "client_msg_id",
    "Type": "string",
    "Required": "No",
    "Description": "Idempotency ID. For the same openid + client_msg_id, only one message will be sent, valid for 10 minutes. Beyond 10 minutes, the effect is not guaranteed. If no idempotency requirement, this field can be left empty."
  }
]
```

### Body.miniprogram `Object Payload`

To be filled when redirecting to Mini Program (If both url and miniprogram are empty, there is no redirection. If both page and miniprogram are provided, redirection to Mini Program takes precedence.)

```json
[
  {
    "Parameter": "appid",
    "Type": "string",
    "Required": "No",
    "Description": "Mini Program AppID"
  },
  {
    "Parameter": "pagepath",
    "Type": "string",
    "Required": "No",
    "Description": "Mini Program Redirection Path"
  }
]
```

### Body.data `Object Payload`

Template content. Must be provided in the format specified by the template (see Notes). The format is like { "key1": { "value": any }, "key2": { "value": any } }

```json
[
  {
    "Parameter": "thing.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "Thing: Can be a combination of Chinese characters, numbers, letters, or symbols, 1-20 characters. (That is, the value of thing1.value is at most 20 characters, the value of thing2.value is at most 20 characters, and so on.)\nSymbols include all visible normal symbols; special invisible symbols are not allowed.\n\nApplicable scope: For keywords like Name, Address, Organization/Institution Name (e.g., Company Name, Bank Name, Hospital Name, Department, Class), and Product Name (e.g., Drug Name, Stock Name, Course Name, Subject, Position)."
  },
  {
    "Parameter": "character_string.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "String: Can be a combination of numbers, letters, or symbols, up to 32 characters.\n\nApplicable scope: For keywords like Number/Code/Serial Number/Order Number/Card Number/Flight Number (e.g., Securities Code, Device Number, Express Tracking Number, Bank Card Number, URL)."
  },
  {
    "Parameter": "time.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "Time: 24-hour time format (supports year/month/day prefix). Supports HH:MM:SS or HH:MM. Supports time ranges connected by the \"~\" symbol, e.g., \"15:01\" or \"2019-10-01 15:01\".\n\nApplicable scope: For time-related keywords."
  },
  {
    "Parameter": "amount.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "Amount: 1 currency symbol + up to 10 digits, decimals allowed, can end with \"Yuan\".\n\nApplicable scope: For amount-related keywords."
  },
  {
    "Parameter": "phone_number.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "Phone Number: Up to 17 characters, consisting of digits and symbols, e.g., +86-0766-66888866.\n\nApplicable scope: For phone number-related keywords."
  },
  {
    "Parameter": "car_number.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "License Plate Number: Up to 8 characters. The first and last characters can be Chinese characters; the rest must be letters or numbers, e.g., Yue A8Z888 Gua.\n\nApplicable scope: For license plate number-related keywords."
  },
  {
    "Parameter": "const.DATA",
    "Type": "string",
    "Required": "No",
    "Description": "Constant: Up to 20 characters; cannot be sent if exceeded. Also requires enumeration (content must be submitted for platform review; can only be sent after review approval). Only reviewed strings and empty strings can be sent.\n\nApplicable scope: For keywords like Status/Method/Type/Reminder/Description/Details (e.g., Payment Status, Queue Status, Weather Status, Logistics Status, Medication Reminder, Repayment Reminder)."
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "msgid",
    "Type": "number",
    "Description": "Message ID"
  },
  {
    "Parameter": "errcode",
    "Type": "number",
    "Description": "Error code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error description"
  }
]
```

## 4. Notes

url and miniprogram are both optional fields. If neither is provided, the template will have no link redirection. If both are provided, redirection to Mini Program takes precedence. Developers can choose one redirection method based on actual needs. If the user's WeChat client version does not support redirection to Mini Program, it will redirect to url.

Notes for each DATA field:

- Symbols: Common symbols other than Chinese, English, and numbers are allowed; control characters such as line breaks are not permitted.
- Time: Formats HH:MM:SS or HH:MM are supported.
- Date: Must include year, month, and day. Supported formats include "y year m month d day," "y year m month," "m month d day," or dates connected by '-', '/', or '.', such as 2018-01-01, 2018/01/01, 2018.01.01, 2018-01, 01-01.

Each template parameter is prefixed with its type. For example, the first numeric template parameter is number01.DATA, and the second is number02.DATA. When sending a template notification, the notification content must match the template parameters. Each template parameter is prefixed with its type. For example, the first numeric template parameter is number01.DATA, and the second is number02.DATA.

For example, if the template content is:

```
Name: {{name01.DATA}}
Amount: {{amount01.DATA}}
Itinerary: {{thing01.DATA}}
Date: {{date01.DATA}}
```

The corresponding JSON is:

```json
{
 "touser": "OPENID",
 "template_id": "TEMPLATE_ID",
 "page": "index",
 "data": {
 "name01": {
 "value": "Some Name"
},
 "amount01": {
 "value": "￥100"
},
 "thing01": {
 "value": "Guangzhou to Beijing"
},
 "date01": {
 "value": "2018-01-01"
}
}
}
```

If parameters do not meet requirements, the following prompt will be received, specifying the invalid fields:
```text
{
 "errcode":47003,
 "errmsg":"thing01.DATA is invalid"
}
```

## 5. Code Example

Request Example

``` json
  {
  "touser": "OPENID",
  "template_id": "ngqIpbwh8bUfcSsECmogfXcV14J0tQlEpBO27izEYtY",
  "url": "http://weixin.qq.com/download",
  "miniprogram": {
    "appid": "wx9183c0f44097c93",
    "pagepath": "index?foo=bar"
  },
  "client_msg_id": "MSG_000001",
  "data": {
    "time4": {
      "value": "2025-11-29 10:00:00~12:00:00"
    },
    "thing7": {
      "value": "TIT Garden" // Max 20 characters
    },
    "thing9": {
      "value": "Mai Duoduo-English,melody" // Max 20 characters
    },
    "thing5": {
      "value": "Ke Ke" // Max 20 characters
    },
    "thing1": {
      "value": "Group T-melody|Tu" // Max 20 characters
    }
  }
}
```

Response Example

``` json
{
  "errcode":0,
  "errmsg":"ok",
  "msgid":200228332
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System busy. Please try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret is incorrect when obtaining access_token, or access_token is invalid. Developers should carefully verify the correctness of the AppSecret or check if the interface is being called for the appropriate Official Account."
  },
  {
    "Error Code": "40003",
    "Error Description": "invalid openid",
    "Solution": "Invalid OpenID. Developers should confirm whether the user (OpenID) has followed the Official Account, or if it is an OpenID from another Official Account."
  },
  {
    "Error Code": "40008",
    "Error Description": "invalid message type",
    "Solution": "Invalid message type"
  },
  {
    "Error Code": "40013",
    "Error Description": "invalid appid",
    "Solution": "Invalid AppID. Developers should check the correctness of the AppID, avoid abnormal characters, and pay attention to case sensitivity."
  },
  {
    "Error Code": "40036",
    "Error Description": "invalid template_id size",
    "Solution": "Invalid template_id length"
  },
  {
    "Error Code": "40037",
    "Error Description": "invalid template_id",
    "Solution": "Invalid template_id"
  },
  {
    "Error Code": "40039",
    "Error Description": "invalid url size",
    "Solution": "Invalid URL length"
  },
  {
    "Error Code": "40249",
    "Error Description": "",
    "Solution": "Sending marketing content is prohibited"
  },
  {
    "Error Code": "43116",
    "Error Description": "",
    "Solution": "Template delivery restricted"
  },
  {
    "Error Code": "47003",
    "Error Description": "",
    "Solution": "Invalid parameter format"
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Certified Only)」 account type calls. Other account types cannot call unless otherwise specified.
