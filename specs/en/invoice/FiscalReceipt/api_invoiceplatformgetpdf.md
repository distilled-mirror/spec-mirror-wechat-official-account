# Query Uploaded PDF Files

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: invoiceplatformgetpdf

This API allows the uploader of invoice PDFs to query previously uploaded invoice or consumption voucher PDFs.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/card/invoice/platform/getpdf?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 26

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
    "Parameter": "action",
    "Type": "String",
    "Required": "Yes",
    "Description": "Set to \"get_url\"."
  },
  {
    "Parameter": "s_media_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "The s_media_id of the invoice."
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "errcode",
    "Type": "Int",
    "Description": "Error Code"
  },
  {
    "Parameter": "errmsg",
    "Type": "String",
    "Description": "Error Message"
  },
  {
    "Parameter": "pdf_url",
    "Type": "String",
    "Description": "The URL of the PDF, which is valid for two hours."
  },
  {
    "Parameter": "pdf_url_expire_time",
    "Type": "Int",
    "Description": "The expiration time of pdf_url, which is 7200 seconds."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
	"action": "get_url",
	"s_media_id": "75195574948725301"
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "pdf_url": "https://mp.weixin.qq.com/intp/invoice/getpdf?action=media_pdf&media_key=dFRnTkV6WCswNjB1V1czZ0tVU3MhaX4yb2pxeEVSY0teSCtuflY6UXAifD5rL09kTjFpOFVWKyJGNCgxTCtkJER6VjFlRCtVU2JKcS5FZw",
  "pdf_url_expire_time": 7200
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or not the most recently obtained one. Developers should verify the validity of the access_token."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "Need Apply",
    "Service Account": "Need Apply"
  }
]
```

- Need Apply：This account type needs to submit an application for this scenario and pass the review before calling。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
