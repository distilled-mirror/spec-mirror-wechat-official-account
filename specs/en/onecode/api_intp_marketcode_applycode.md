# Apply for QR Code API

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: intp_marketcode_applycode

The Apply for QR Code API is used to batch-generate a specified number of marketing codes.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/intp/marketcode/applycode?access_token=ACCESS_TOKEN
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
    "Parameter": "code_count",
    "Type": "number",
    "Required": "Yes",
    "Description": "The number of codes to apply for. Must be ≥10,000, ≤20,000,000, and an integer multiple of 10,000."
  },
  {
    "Parameter": "isv_application_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "The external order number. The same isv_application_id is considered the same application order."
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
    "Description": "Error code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error description"
  },
  {
    "Parameter": "application_id",
    "Type": "number",
    "Description": "Application order number"
  }
]
```

## 4. Notes

1. The code_count parameter must be an integer multiple of 10,000, ranging from 10,000 to 20,000,000.
2. The same isv_application_id is considered the same application order.

## 5. Code Example

Request Example

``` json
{
  "code_count": 100000,
  "isv_application_id": "testid124"
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "application_id": 581865877
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or not the latest one. Please verify the validity of the access_token."
  },
  {
    "Error Code": "40002",
    "Error Description": "invalid grant_type",
    "Solution": "Invalid credential type"
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Need Apply)」 account type calls. Other account types cannot call unless otherwise specified.
