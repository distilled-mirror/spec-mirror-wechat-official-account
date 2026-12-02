# Parse the scanned invoice title QR code

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: invoicescantitle

After scanning the invoice title QR code located in the user's "Me - Personal Information - My Invoice Titles" section, you can retrieve the user's invoice title information by calling this API.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/card/invoice/scantitle?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API does not support third-party platform calls.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md)"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "scan_text",
    "Type": "string",
    "Required": "Yes",
    "Example": "xxx_scan_data_xxx",
    "Description": "Raw data obtained from scanning the code"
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
    "Parameter": "title_type",
    "Type": "number",
    "Description": "0 - Organization invoice title, 1 - Personal invoice title"
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Description": "Invoice title"
  },
  {
    "Parameter": "phone",
    "Type": "string",
    "Description": "Contact information"
  },
  {
    "Parameter": "tax_no",
    "Type": "string",
    "Description": "Tax ID number"
  },
  {
    "Parameter": "addr",
    "Type": "string",
    "Description": "Address"
  },
  {
    "Parameter": "bank_type",
    "Type": "string",
    "Description": "Bank type"
  },
  {
    "Parameter": "bank_no",
    "Type": "string",
    "Description": "Bank account number"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "scan_ text": "https://mp.weixin.qq.com/intp/invoice/usertitlewxa?action=list_auth&invoice_key=abcd"
}
```

Response Example

``` json
{
  "errcode" : 0,
  "errmsg" : "ok",
  "tax_no": "1286715052",
  "addr": "abc",
  "title": "User invoice title",
  "bank_type":"Bank",
  "phone":"123456"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "An error occurred with the AppSecret when obtaining the access_token, or the access_token is invalid. Please carefully verify the correctness of the AppSecret, or ensure that the API is being called for the appropriate Official Account."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "Certified Only",
    "Service Account": "Certified Only",
    "Mobile App": "✔"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
