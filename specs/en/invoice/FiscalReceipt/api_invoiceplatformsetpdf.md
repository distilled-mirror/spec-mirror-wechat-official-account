# Upload Invoice PDF

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: invoiceplatformsetpdf

Merchant or the billing platform can upload a PDF using this API. After the PDF is successfully uploaded, a media file identifier is returned. This identifier can then be used with the insert card API to associate the PDF with the user's invoice card and insert it into the recipient's card package.

Note: If a successfully uploaded PDF is not associated with an invoice card and sent to the user's card package within three days, it will be deleted. If Merchant or the billing platform needs to associate the invoice card after three days have passed, the PDF must be re-uploaded.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/card/invoice/platform/setpdf?access_token=ACCESS_TOKEN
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
    "Parameter": "pdf",
    "Type": "formdata",
    "Required": "Yes",
    "Description": "Media file identifier in form-data, including filename, filelength, content-type, and other information."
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
    "Description": "Error code"
  },
  {
    "Parameter": "errmsg",
    "Type": "String",
    "Description": "Error message"
  },
  {
    "Parameter": "s_media_id",
    "Type": "String",
    "Description": "64-bit integer. Used to associate the PDF with the invoice card when inserting the invoice card into the user's card package. The s_media_id is valid for 3 days. If the s_media_id is not associated with an invoice card within 3 days, the PDF will be automatically destroyed."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` bash
curl -F 'pdf=@test.pdf' 'https://api.weixin.qq.com/card/invoice/platform/setpdf?access_token=ACCESS_TOCKEN'
```

Response Example

``` json
{
	"errcode":0,
  "errmsg":"ok",
  "s_media_id":"3015806758683707"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or not the latest one obtained. Please verify the validity of the access_token."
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
