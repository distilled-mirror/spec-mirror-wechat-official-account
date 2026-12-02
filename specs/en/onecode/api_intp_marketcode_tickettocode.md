# CODE_TICKET to CODE Exchange API

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: intp_marketcode_tickettocode

Converts the temporary ticket obtained from user scanning into a formal marketing code

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/intp/marketcode/tickettocode
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 46

- After the service provider obtains one of the permission set authorizations, it can use [authorizer_access_token](/doc/oplatform/developers/dev/AuthorizerAccessToken.en.md) to call on behalf of Merchant, for details please refer to [Third-party Call](/doc/oplatform/Third-party_Platforms/2.0/Before_Develop/call_interface.en.md) documentation.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

None

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "openid",
    "Type": "string",
    "Required": "Yes",
    "Description": "The user's OpenID"
  },
  {
    "Parameter": "code_ticket",
    "Type": "string",
    "Required": "Yes",
    "Description": "The code_ticket parameter carried during the redirect"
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
    "Description": "Error message. Returns the information. If errcode is not 0, errmsg contains the error details"
  },
  {
    "Parameter": "code",
    "Type": "string",
    "Description": "Original code. Returns the original code data and the corresponding activation information"
  },
  {
    "Parameter": "application_id",
    "Type": "number",
    "Description": "Application number"
  },
  {
    "Parameter": "isv_application_id",
    "Type": "string",
    "Description": "External order number"
  },
  {
    "Parameter": "activity_name",
    "Type": "string",
    "Description": "Campaign name"
  },
  {
    "Parameter": "product_brand",
    "Type": "string",
    "Description": "Product brand"
  },
  {
    "Parameter": "product_title",
    "Type": "string",
    "Description": "Product title"
  },
  {
    "Parameter": "wxa_appid",
    "Type": "string",
    "Description": "The AppID of Mini Program"
  },
  {
    "Parameter": "wxa_path",
    "Type": "string",
    "Description": "The path of Mini Program"
  },
  {
    "Parameter": "code_start",
    "Type": "number",
    "Description": "Starting position of the activation code segment, e.g., 0 (inclusive)"
  },
  {
    "Parameter": "code_end",
    "Type": "number",
    "Description": "Ending position of the activation code segment, e.g., 9999 (inclusive)"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "code_ticket":"6cb4bc95e1f1abc97034cbe8fd484989",
  "openid":"oiV2luCau8Cx0TMOy9lvZSLqRcKc"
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
  "wxa_appid":"wx3sxjifjwojfsffef",
  "wxa_path":"pages/index/index"，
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
    "Solution": "The access_token is invalid or not the latest one. Developers should verify the validity of the access_token"
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Need Apply)」 account type calls. Other account types cannot call unless otherwise specified.
