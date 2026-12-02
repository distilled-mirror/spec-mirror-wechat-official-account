# Generate a QR Code with Parameters

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: createQRCode

Create a QR code ticket for generating a QR code with parameters.

There are currently two types of QR codes:
1. Temporary QR code: Has an expiration time. The maximum validity period can be set to 30 days (i.e., 2,592,000 seconds) after generation, but a larger quantity can be generated. Temporary QR codes are primarily used for business scenarios such as account binding where permanent storage of the QR code is not required.
2. Permanent QR code: No expiration time, but limited in quantity (currently up to 100,000). Permanent QR codes are primarily used for scenarios such as account binding and user source tracking.

When users scan a QR code with a scene value, one of the following two events may be pushed:
1. If the user has not yet followed the Official Account, the user can follow it. After following, WeChat will push the "follow with scene value" event to the developer.
2. If the user has already followed the Official Account, they will automatically enter the chat session upon scanning. WeChat will also push the "scan with scene value" event to the developer.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/qrcode/create?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.qrcode.create

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 3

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
    "Parameter": "expire_seconds",
    "Type": "number",
    "Required": "No",
    "Example": "604800",
    "Description": "QR code validity duration (in seconds), maximum 2,592,000. Required only for temporary QR codes."
  },
  {
    "Parameter": "action_name",
    "Type": "string",
    "Required": "Yes",
    "Example": "QR_SCENE",
    "Description": "QR code type: QR_SCENE (Temporary Integer) / QR_STR_SCENE (Temporary String) / QR_LIMIT_SCENE (Permanent Integer) / QR_LIMIT_STR_SCENE (Permanent String)"
  },
  {
    "Parameter": "action_info",
    "Type": "object",
    "Required": "Yes",
    "Example": "-",
    "Description": "Detailed QR code information"
  }
]
```

### Body.action_info `Object Payload`

Detailed QR code information

```json
[
  {
    "Parameter": "scene",
    "Type": "object",
    "Required": "No",
    "Description": "Scene information"
  }
]
```

### Body.action_info.scene `Object Payload`

Scene information

```json
[
  {
    "Parameter": "scene_id",
    "Type": "number",
    "Required": "No",
    "Example": "123",
    "Description": "Scene value ID. For temporary QR codes, it is a 32-bit non-zero integer. For permanent QR codes, the maximum value is 100,000 (the parameter currently supports values from 1 to 100,000 only)."
  },
  {
    "Parameter": "scene_str",
    "Type": "string",
    "Required": "No",
    "Example": "test",
    "Description": "Scene value ID (String format). String type, with a length limit of 1 to 64 characters."
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "ticket",
    "Type": "string",
    "Description": "The obtained QR code ticket. This ticket can be used to exchange for the QR code within its validity period."
  },
  {
    "Parameter": "expire_seconds",
    "Type": "number",
    "Description": "The validity duration of this QR code, in seconds. The maximum duration shall not exceed 2,592,000 (i.e., 30 days)."
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Description": "The decoded URL of the QR code image. Developers can generate the required QR code image based on this URL."
  }
]
```

## 4. Notes

Supports two types of QR codes: Temporary and Permanent:
1. Temporary QR codes are created via QR_SCENE/QR_STR_SCENE and require setting expire_seconds
2. Permanent QR codes are created via QR_LIMIT_SCENE/QR_LIMIT_STR_SCENE

##### Exchange Ticket for QR Code

After obtaining the QR code ticket, developers can use the ticket to exchange for the QR code image. Note that this API can be called without a login state.

``` bash
GET https://mp.weixin.qq.com/cgi-bin/showqrcode?ticket=TICKET
```
Note: Remember to perform UrlEncode on the TICKET.

Response: If the ticket is valid, the HTTP status code is 200, and the response is an image that can be displayed or downloaded directly.

HTTP headers (example) are as follows:
``` bash
Accept-Ranges:bytes
Cache-control:max-age=604800
Connection:keep-alive
Content-Length:28026
Content-Type:image/jpg
Date:Wed, 16 Oct 2013 06:37:10 GMT
Expires:Wed, 23 Oct 2013 14:37:10 +0800
Server:nginx/1.4.1
```

In case of an error (e.g., invalid ticket), HTTP error code 404 is returned.

## 5. Code Example

Request Example

``` json
{
  "expire_seconds": 604800,
  "action_name": "QR_SCENE",
  "action_info": {
    "scene": {
      "scene_id": 123
    }
  }
}
```

Response Example

``` json
{
  "ticket": "gQH47joAAAAAAAAAASxodHRwOi8vd2VpeGlu...",
  "expire_seconds": 60,
  "url": "http://weixin.qq.com/q/kZgfwMTm72WWPkovabbI"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System is busy. Please wait a moment and try again."
  },
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret error when obtaining access_token, or the access_token is invalid. Developers should carefully verify the correctness of the AppSecret or check if they are calling the API for the correct Official Account."
  },
  {
    "Error Code": "40052",
    "Error Description": "invalid action name",
    "Solution": "Invalid action value"
  },
  {
    "Error Code": "40053",
    "Error Description": "invalid action info  please checkdocument",
    "Solution": ""
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Certified Only)」 account type calls. Other account types cannot call unless otherwise specified.
