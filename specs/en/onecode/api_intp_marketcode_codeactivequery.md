# Query QR Code Activation Status API

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: intp_marketcode_codeactivequery

Query QR Code Activation Status and Associated Information

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/intp/marketcode/codeactivequery?access_token=ACCESS_TOKEN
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
    "Required": "No",
    "Description": "Application Number"
  },
  {
    "Parameter": "code_index",
    "Type": "number",
    "Required": "No",
    "Description": "Offset of the code within the batch. Required when application_id is provided"
  },
  {
    "Parameter": "code_url",
    "Type": "string",
    "Required": "No",
    "Description": "28-character regular code string. Choose one between code and code_url"
  },
  {
    "Parameter": "code",
    "Type": "string",
    "Required": "No",
    "Description": "9-character string original code. Choose one between code and code_url"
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
    "Description": "Return status code, 0"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error message. If errcode is not 0, errmsg contains the error information. If errcode is 0, the following fields are returned"
  },
  {
    "Parameter": "code",
    "Type": "string",
    "Description": "Original code. Returns original code data along with the corresponding activation information"
  },
  {
    "Parameter": "application_id",
    "Type": "number",
    "Description": "Application Number"
  },
  {
    "Parameter": "isv_application_id",
    "Type": "string",
    "Description": "External Order Number"
  },
  {
    "Parameter": "activity_name",
    "Type": "string",
    "Description": "Activity Name"
  },
  {
    "Parameter": "product_brand",
    "Type": "string",
    "Description": "Product Brand"
  },
  {
    "Parameter": "product_title",
    "Type": "string",
    "Description": "Product Title"
  },
  {
    "Parameter": "wxa_appid",
    "Type": "string",
    "Description": "appid of Mini Program"
  },
  {
    "Parameter": "wxa_path",
    "Type": "string",
    "Description": "path of Mini Program"
  },
  {
    "Parameter": "wxa_type",
    "Type": "number",
    "Description": "Version of Mini Program"
  },
  {
    "Parameter": "code_start",
    "Type": "number",
    "Description": "Start position of the activation code segment, e.g., 0 (inclusive)"
  },
  {
    "Parameter": "code_end",
    "Type": "number",
    "Description": "End position of the activation code segment, e.g., 9999 (inclusive)"
  }
]
```

## 4. Notes

Supports two query methods: application_id + code_index or code/URL

## 5. Code Example

Request Example

``` json
{
  "code_url":"P.URL.CN/0U.JYJXP3HJI2C98A9O"
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "code": "8",
  "code_start": 0,
  "code_end": 200,
  "activity_name": "test_name",
  "product_brand": "test_brand",
  "product_title": "test_title",
  "product_code": "test_code",
  "wxa_appid": "test_appid",
  "wxa_path": "test_path"
  "application_id":581865877,
  "isv_application_id":"test_id"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "access_token is invalid or not the most recently obtained access_token. Please verify the validity of the access_token"
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Need Apply)」 account type calls. Other account types cannot call unless otherwise specified.
