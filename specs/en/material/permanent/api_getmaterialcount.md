# Get the Total Number of Permanent Materials

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getMaterialCount

This API is used to retrieve the total count of permanent materials for a Mini Program.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/cgi-bin/material/get_materialcount?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.material.getMaterialCount

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 11, 100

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
    "Parameter": "voice_count",
    "Type": "number",
    "Description": "Total number of voice materials"
  },
  {
    "Parameter": "video_count",
    "Type": "number",
    "Description": "Total number of video materials"
  },
  {
    "Parameter": "image_count",
    "Type": "number",
    "Description": "Total number of image materials"
  },
  {
    "Parameter": "news_count",
    "Type": "number",
    "Description": "Total number of graphic message materials"
  },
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

1. The total number of permanent materials includes those managed in the Official Account Management System.
2. The upper limit for the total number of images and graphic message materials (including single and multiple graphics) is 100,000. The upper limit for other types of materials is 1,000.
3. The HTTPS protocol is required to call this API.

## 5. Code Example

### 5.1 Success example

Request Example

``` json
{}
```

Response Example

``` json
{
  "voice_count": 5,
  "video_count": 3,
  "image_count": 10,
  "news_count": 7
}
```

### 5.2 Error example

Request Example

``` json
{}
```

Response Example

``` json
{
  "errcode": -1,
  "errmsg": "system error"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System error"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect when obtaining the access_token, or the access_token is invalid. Please carefully verify the correctness of the AppSecret, or check whether you are calling the API for the correct Official Account."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "✔",
    "Service Account": "✔"
  }
]
```

- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
