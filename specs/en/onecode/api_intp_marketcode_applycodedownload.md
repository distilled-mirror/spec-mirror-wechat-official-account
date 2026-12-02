# Download QR Code Package API

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: intp_marketcode_applycodedownload

Download the generated QR code data package

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/intp/marketcode/applycodedownload?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 46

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
    "Parameter": "application_id",
    "Type": "number",
    "Required": "Yes",
    "Description": "Application ID"
  },
  {
    "Parameter": "code_start",
    "Type": "number",
    "Required": "Yes",
    "Description": "Start position, obtained from the Query QR Code Application API"
  },
  {
    "Parameter": "code_end",
    "Type": "number",
    "Required": "Yes",
    "Description": "End position, obtained from the Query QR Code Application API"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "buffer",
    "Type": "formdata",
    "Description": "File buffer. It must be base64 decoded before performing the decryption operation (see 3.1 for decryption)"
  },
  {
    "Parameter": "errcode",
    "Type": "number",
    "Description": "Return status code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error message"
  }
]
```

## 4. Notes

Ensure the application status is FINISH before downloading

## 5. Code Example

Request Example

``` json
{
  "application_id":581865877,
  "code_start": 0,
  "code_end": 49999
}
```

Response Example

``` json
{
  "errcode":0,
  "errmsg":"ok",
  "buffer": "ajfiwejfoiawjfijweofi"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or is not the most recently obtained access_token. Please ensure the developer verifies the validity of the access_token"
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Need Apply)」 account type calls. Other account types cannot call unless otherwise specified.
