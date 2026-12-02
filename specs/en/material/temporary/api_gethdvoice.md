# Retrieve High-Definition Audio Material

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getHDVoice

This API is used to retrieve temporary audio materials uploaded via the `uploadVoice` interface of the JSSDK. The format is Speex with a 16K sampling rate. This audio is clearer than that retrieved via the temporary material retrieval API (format: AMR, 8K sampling rate), making it suitable for high-quality requirements such as speech recognition.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/cgi-bin/media/get/jssdk?access_token=ACCESS_TOKEN&media_id=MEDIA_ID
```

### Cloud Call

- Call Method: officialAccount.media.getFromJSSDK

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 1, 8-9, 11, 100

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
  },
  {
    "Parameter": "media_id",
    "Type": "string",
    "Required": "Yes",
    "Example": "MEDIA_ID",
    "Description": "\u0000INLINECODE_2\u0000 returned by the \u0000INLINECODE_3\u0000 API"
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
  }
]
```

## 4. Notes

Transcoding is required using a Speex decoding library. For the decoding library, see the documentation link.

## 5. Code Example

### 5.1 Error request

Request Example

``` json
curl -I -G "https://api.weixin.qq.com/cgi-bin/media/get/jssdk?access_token=ACCESS_TOKEN&media_id=MEDIA_ID"
```

Response Example

``` json
{
  "errcode": 40007,
  "errmsg": "invalid media_id"
}
```

### 5.2 Normal request

Request Example

``` json
curl -I -G "https://api.weixin.qq.com/cgi-bin/media/get/jssdk?access_token=ACCESS_TOKEN&media_id=MEDIA_ID"
```

Response Example

``` bash
file buffer
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40007",
    "Error Description": "invalid media_id",
    "Solution": "Invalid media ID"
  }
]
```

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
