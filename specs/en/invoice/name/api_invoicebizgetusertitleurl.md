# Record Invoice Title to User's WeChat

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: invoicebizgetusertitleurl

This API is used to obtain a link for adding and saving invoice title information. The returned link must be sent to the user for confirmation.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/card/invoice/biz/getusertitleurl?access_token=ACCESS_TOKEN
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
    "Parameter": "title",
    "Type": "string",
    "Required": "No",
    "Description": "Invoice title. Required when user_fill is 0."
  },
  {
    "Parameter": "phone",
    "Type": "string",
    "Required": "No",
    "Description": "Contact number. Must consist of digits or \"-\"."
  },
  {
    "Parameter": "tax_no",
    "Type": "string",
    "Required": "No",
    "Description": "Tax number. Must be 15-20 digits or English letters."
  },
  {
    "Parameter": "addr",
    "Type": "string",
    "Required": "No",
    "Description": "Address"
  },
  {
    "Parameter": "bank_type",
    "Type": "string",
    "Required": "No",
    "Description": "Bank type"
  },
  {
    "Parameter": "bank_no",
    "Type": "string",
    "Required": "No",
    "Description": "Bank account number"
  },
  {
    "Parameter": "user_fill",
    "Type": "number",
    "Required": "No",
    "Description": "0: Title set by the enterprise; 1: Title filled in by the user."
  },
  {
    "Parameter": "out_title_id",
    "Type": "string",
    "Required": "No",
    "Description": "Invoice code"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "url",
    "Type": "string",
    "Description": "User confirmation link"
  },
  {
    "Parameter": "errcode",
    "Type": "number",
    "Description": "Error code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error description"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "tax_no": "1286715052",
  "addr": "abc",
  "title": "User Title",
  "bank_type":"Bank",
  "phone":"123456"
}
```

Response Example

``` json
{
  "url":"https://xxx",
  "errcode": 0,
  "errcode": "ok"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential",
    "Solution": "Invalid credential type"
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "✔",
    "Service Account": "✔",
    "Mobile App": "✔"
  }
]
```

- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
