# Activate QR Code API

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: intp_marketcode_codeactive

Activate QR codes within a specified range for actual marketing campaigns.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/intp/marketcode/codeactive?access_token=ACCESS_TOKEN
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
    "Description": "Application Order Number"
  },
  {
    "Parameter": "activity_name",
    "Type": "string",
    "Required": "Yes",
    "Description": "Activity Name. Used for distinguishing activities in data analysis. Please name it properly."
  },
  {
    "Parameter": "product_brand",
    "Type": "string",
    "Required": "Yes",
    "Description": "Product Brand. Used for distinguishing brands in data analysis. Please name it properly."
  },
  {
    "Parameter": "product_title",
    "Type": "string",
    "Required": "Yes",
    "Description": "Product Title. Used for distinguishing products in data analysis. Please name it properly."
  },
  {
    "Parameter": "product_code",
    "Type": "string",
    "Required": "Yes",
    "Description": "Product Barcode. EAN product barcode. Please fill it in correctly."
  },
  {
    "Parameter": "wxa_appid",
    "Type": "string",
    "Required": "Yes",
    "Description": "AppID of Mini Program. The AppID of Mini Program that users are redirected to after scanning."
  },
  {
    "Parameter": "wxa_path",
    "Type": "string",
    "Required": "Yes",
    "Description": "Path of Mini Program. The path of Mini Program that users are redirected to after scanning."
  },
  {
    "Parameter": "wxa_type",
    "Type": "number",
    "Required": "No",
    "Description": "Version of Mini Program. Defaults to 0 (Release Version), 1 (Development Version), and 2 (Trial Version)."
  },
  {
    "Parameter": "code_start",
    "Type": "number",
    "Required": "Yes",
    "Description": "Start position of the activated code range. For example, 0 (inclusive)."
  },
  {
    "Parameter": "code_end",
    "Type": "number",
    "Required": "Yes",
    "Description": "End position of the activated code range. For example, 9999 (inclusive)."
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
    "Description": "Status Code returned. 0"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error message. Returned information. If errcode is not 0, errmsg contains the error details."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "application_id":581865877,
  "code_start":0,
  "code_end":200,
  "activity_name":"test_name",
  "product_brand":"test_brand",
  "product_title":"test_title",
  "product_code":"test_code",
  "wxa_appid":"wx3sxjifjwojfsffef",
  "wxa_path":"pages/index/index"
}
```

Response Example

``` json
{
  "errcode":0,
  "errmsg":"ok"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "access_token is invalid or not the latest one obtained. Developers should verify the validity of the access_token."
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Need Apply)」 account type calls. Other account types cannot call unless otherwise specified.
