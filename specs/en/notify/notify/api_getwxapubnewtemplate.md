# Get the list of existing templates

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getwxapubnewtemplate

This API is used to retrieve the list of existing templates under the current account.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/wxaapi/newtmpl/gettemplate?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.newtmpl.getTemplate

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 18, 89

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

None

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "errcode",
    "Type": "number",
    "Description": "Error code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error message"
  },
  {
    "Parameter": "data",
    "Type": "objarray",
    "Description": "Template list"
  }
]
```

">

### Res.data(Array) `Object Payload`

Template list

```json
[
  {
    "Parameter": "priTmplId",
    "Type": "string",
    "Description": "The template ID added to the account, required for sending Mini Program subscription messages"
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Description": "Template title"
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Description": "Template content"
  },
  {
    "Parameter": "example",
    "Type": "string",
    "Description": "Template content example"
  },
  {
    "Parameter": "type",
    "Type": "number",
    "Description": "Template type. 2 indicates one-time subscription, and 3 indicates long-term subscription."
  },
  {
    "Parameter": "keywordEnumValueList",
    "Type": "objarray",
    "Description": "Enumeration parameter value range"
  }
]
```

__keywordEnumValueList">

### Res.data(Array).keywordEnumValueList `Object Payload`

Enumeration parameter value range

```json
[
  {
    "Parameter": "keywordCode",
    "Type": "string",
    "Description": "Key of the enumeration parameter"
  },
  {
    "Parameter": "enumValueList",
    "Type": "array",
    "Description": "List of enumeration parameter value ranges"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

### 5.1 HTTPS request example

Request Example

``` json
GET https://api.weixin.qq.com/wxaapi/newtmpl/gettemplate?access_token=ACCESS_TOKEN
```

Response Example

```json
{
  "errcode": 0,
  "errmsg": "ok",
  "data": [
    {
      "priTmplId": "9Aw5ZV1j9xdWTFEkqCpZ7mIBbSC34khK55OtzUPl0rU",
      "title": "Registration Result Notification",
      "content": "Meeting Time:{{date2.DATA}}\nMeeting Location:{{thing1.DATA}}\n",
      "example": "Meeting Time:August 8, 2016\nMeeting Location:TIT Conference Room\n",
      "type": 2
    },
    {
      "priTmplId": "cy_DfOZL7lypxHh3ja3DyAUbn1GYQRGwezuy5LBTFME",
      "title": "Washer Malfunction Reminder",
      "content": "Completion Time:{{time1.DATA}}\nLocation:{{enum_string2.DATA}}\nDescription:{{enum_string3.DATA}}\n",
      "example": "Completion Time:October 21, 2021 12:00:00\nLocation:Living Room\nDescription:The device has malfunctioned causing abnormal operation. Please check it promptly.\n",
      "keywordEnumValueList": [
        {
          "enumValueList": [
            "Living Room",
            "Dining Room",
            "Kitchen",
            "Bedroom",
            "Master Bedroom",
            "Second Bedroom",
            "Guest Bedroom",
            "Parents' Room",
            "Kids' Room",
            "Boy's Room",
            "Girl's Room",
            "Bathroom",
            "Master Bathroom",
            "Shared Bathroom",
            "Walk-in Closet",
            "Study",
            "Game Room",
            "Balcony",
            "Basement",
            "Storage Room",
            "Garage",
            "Maid's Room",
            "Other Rooms"
          ],
          "keywordCode": "enum_string2.DATA"
        },
        {
          "enumValueList": [
            "The device has malfunctioned causing abnormal operation. Please check it promptly."
          ],
          "keywordCode": "enum_string3.DATA"
        }
      ],
      "type": 3
    }
  ]
}
```

### 5.2 Cloud Function call example

Request Example

``` js
const cloud = require('wx-server-sdk')
cloud.init({
  env: cloud.DYNAMIC_CURRENT_ENV,
})
exports.main = async (event, context) => {
  try {
    const result = await cloud.openapi.subscribeMessage.getTemplateList({})
    return result
  } catch (err) {
    return err
  }
}
```

Response Example

```json
{
  "errCode": 0,
  "errMsg": "openapi.subscribeMessage.getTemplateList:ok",
  "data": [
    {
      "priTmplId": "9Aw5ZV1j9xdWTFEkqCpZ7mIBbSC34khK55OtzUPl0rU",
      "title": "Registration Result Notification",
      "content": "Meeting Time:{{date2.DATA}}\nMeeting Location:{{thing1.DATA}}\n",
      "example": "Meeting Time:August 8, 2016\nMeeting Location:TIT Conference Room\n",
      "type": 2
    },
    {
      "priTmplId": "cy_DfOZL7lypxHh3ja3DyAUbn1GYQRGwezuy5LBTFME",
      "title": "Washer Malfunction Reminder",
      "content": "Completion Time:{{time1.DATA}}\nLocation:{{enum_string2.DATA}}\nDescription:{{enum_string3.DATA}}\n",
      "example": "Completion Time:October 21, 2021 12:00:00\nLocation:Living Room\nDescription:The device has malfunctioned causing abnormal operation. Please check it promptly.\n",
      "keywordEnumValueList": [
        {
          "enumValueList": [
            "Living Room",
            "Dining Room",
            "Kitchen",
            "Bedroom",
            "Master Bedroom",
            "Second Bedroom",
            "Guest Bedroom",
            "Parents' Room",
            "Kids' Room",
            "Boy's Room",
            "Girl's Room",
            "Bathroom",
            "Master Bathroom",
            "Shared Bathroom",
            "Walk-in Closet",
            "Study",
            "Game Room",
            "Balcony",
            "Basement",
            "Storage Room",
            "Garage",
            "Maid's Room",
            "Other Rooms"
          ],
          "keywordCode": "enum_string2.DATA"
        },
        {
          "enumValueList": [
            "The device has malfunctioned causing abnormal operation. Please check it promptly."
          ],
          "keywordCode": "enum_string3.DATA"
        }
      ],
      "type": 3
    }
  ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System busy. Please have the developer wait a moment and try again."
  },
  {
    "Error Code": "404",
    "Error Description": "404 not found",
    "Solution": "Please check if the calling method is correct [get|post]."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect when obtaining access_token, or the access_token is invalid. Please have the developer carefully verify the correctness of the AppSecret, or check if the API is being called for the appropriate Official Account."
  },
  {
    "Error Code": "200100",
    "Error Description": "Invalid account type.",
    "Solution": "Please use a Mini Program account to make the call."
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
    "Service Account": "Certified Only",
    "Mini Game": "✔"
  }
]
```

- ✔：This account type can call this API。
- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
