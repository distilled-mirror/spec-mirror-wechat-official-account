# Query QR Code Application API

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: intp_marketcode_applycodequery

Query the status and detailed information of a QR code application

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/intp/marketcode/applycodequery?access_token=ACCESS_TOKEN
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
    "Parameter": "isv_application_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "External ID. The same isv_application_id is considered the same application."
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
    "Description": "Return status code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error message"
  },
  {
    "Parameter": "status",
    "Type": "string",
    "Description": "Application status"
  },
  {
    "Parameter": "application_id",
    "Type": "number",
    "Description": "Application ID"
  },
  {
    "Parameter": "isv_application_id",
    "Type": "string",
    "Description": "External ID. The same isv_application_id is considered the same application."
  },
  {
    "Parameter": "code_generate_list",
    "Type": "objarray",
    "Description": "QR code information"
  },
  {
    "Parameter": "create_time",
    "Type": "number",
    "Description": "Creation time"
  },
  {
    "Parameter": "update_time",
    "Type": "number",
    "Description": "Update time"
  }
]
```

">

### Res.code_generate_list(Array) `Object Payload`

QR code information

```json
[
  {
    "Parameter": "code_start",
    "Type": "number",
    "Description": "Start position"
  },
  {
    "Parameter": "code_end",
    "Type": "number",
    "Description": "End position"
  }
]
```

## 4. Notes

You must query the application status using either application_id or isv_application_id.

## 5. Code Example

Request Example

``` json
{
  "application_id": "581865877"
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "status": "FINISH",
  "code_generate_list": [
    {
      "code_start": 0,
      "code_end": 49999
    }
  ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or is not the most recently obtained access_token. Please verify the validity of the access_token."
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Need Apply)」 account type calls. Other account types cannot call unless otherwise specified.
