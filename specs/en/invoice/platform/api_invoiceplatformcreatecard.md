# Create Invoice Card Template

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: invoiceplatformcreatecard

This interface allows you to create an invoice card template for a Merchant, configuring custom fields on the invoice card template for that Merchant. The card_id generated when creating the invoice card template will be referenced when creating the invoice card. Therefore, creating an invoice card template is the foundation for creating an invoice card.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/card/invoice/platform/createcard?access_token=ACCESS_TOKEN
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
    "Parameter": "invoice_info",
    "Type": "object",
    "Required": "Yes",
    "Description": "Invoice template object"
  }
]
```

### Body.invoice_info `Object Payload`

Invoice template object

```json
[
  {
    "Parameter": "base_info",
    "Type": "object",
    "Required": "Yes",
    "Description": "Basic information of the invoice card template"
  },
  {
    "Parameter": "payee",
    "Type": "string",
    "Required": "Yes",
    "Description": "The full name of the payee (issuer), displayed in the invoice details. It is recommended to have one invoice card template per payee."
  },
  {
    "Parameter": "type",
    "Type": "string",
    "Required": "Yes",
    "Description": "Invoice type"
  }
]
```

### Body.invoice_info.base_info `Object Payload`

Basic information of the invoice card template

```json
[
  {
    "Parameter": "logo_url",
    "Type": "string",
    "Required": "Yes",
    "Description": "The logo of the invoice merchant. Please use the permanent material interface."
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Required": "Yes",
    "Description": "Payee name (displayed in the list). The limit is 9 Chinese characters. It is recommended to fill in the abbreviation of the Merchant."
  },
  {
    "Parameter": "custom_url_name",
    "Type": "string",
    "Required": "No",
    "Description": "The name of the custom entry for the invoicing platform. Used together with the custom_url field. The length is limited to 5 Chinese characters."
  },
  {
    "Parameter": "custom_url",
    "Type": "string",
    "Required": "No",
    "Description": "The URL link for the custom entry of the invoicing platform. The link for jumping out of the invoice includes invoice parameters to identify which invoice the link originated from."
  },
  {
    "Parameter": "custom_url_sub_title",
    "Type": "string",
    "Required": "No",
    "Description": "Tips displayed to the right of the entry. The length is limited to 6 Chinese characters."
  },
  {
    "Parameter": "promotion_url_name",
    "Type": "string",
    "Required": "No",
    "Description": "Custom entry for marketing scenarios"
  },
  {
    "Parameter": "promotion_url",
    "Type": "string",
    "Required": "No",
    "Description": "The URL link for the entry to jump out. The link for jumping out of the invoice includes invoice parameters to identify which invoice the link originated from."
  },
  {
    "Parameter": "promotion_url_sub_title",
    "Type": "string",
    "Required": "No",
    "Description": "Tips displayed to the right of the entry. The length is limited to 6 Chinese characters."
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "errcode",
    "Type": "string",
    "Description": "Error code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error message"
  },
  {
    "Parameter": "card_id",
    "Type": "string",
    "Description": "If the error code is 0, the invoice card template ID is returned. This ID is used as a required parameter when calling the card insertion API after the Merchant invoice is generated."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "invoice_info": {
    "base_info": {
      "logo_url": "http://mmbiz.qpic.cn/mmbiz/iaL1LJM1mF9aRKPZJkmG8xXhiaHqkKSVMMWeN3hLut7X7hicFNjakmxibMLGWpXrEXB33367o7zHN0CwngnQY7zb7g/0",
      "title": "xx company",
      "custom_url_name": "xyz",
      "custom_url": "xyz",
      "custom_url_sub_title": "xyz",
      "promotion_url_name": "puname",
      "promotion_url": "purl",
      "promotion_url_sub_title": "ptitle",
    },
    "type": " Guangdong Province VAT General Invoice ",
    "payee": " Test - Payee ",
  }
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "card_id": "pjZ8Yt9WoOePThU0NfUKz5-tBEWU"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40078",
    "Error Description": "invalid card status",
    "Solution": "card_id is not authorized. If a developer encounters this error in the sandbox environment, it is mainly because the WeChat account calling the API has not been added to the test whitelist. If a developer encounters this error in the production environment, the main reasons may be: the Official Account calling the API has not enabled card and coupon permissions, or the interval between creating the card_id and inserting the card is too short."
  },
  {
    "Error Code": "72015",
    "Error Description": "unauthorized create invoice",
    "Solution": "No operation permission. Please check if the corresponding permission has been enabled."
  },
  {
    "Error Code": "72017",
    "Error Description": "invalid invoice title",
    "Solution": "Inconsistent invoice title."
  },
  {
    "Error Code": "72023",
    "Error Description": "invoice has been lock by others",
    "Solution": "The invoice has been locked by another Official Account. This generally occurs when the invoice has entered the subsequent reimbursement process, and the reimbursement company's Official Account, corporate account, or App has locked the invoice."
  },
  {
    "Error Code": "72024",
    "Error Description": "invoice status error",
    "Solution": "Invalid invoice status."
  },
  {
    "Error Code": "72025",
    "Error Description": "invoice token error",
    "Solution": "Invalid wx_invoice_token."
  },
  {
    "Error Code": "72028",
    "Error Description": "invoice never set pay mch info",
    "Solution": "WeChat Pay Merchant information is not configured."
  },
  {
    "Error Code": "72029",
    "Error Description": "invoice never set auth field",
    "Solution": "Authorization fields are not configured."
  },
  {
    "Error Code": "72030",
    "Error Description": "invalid mchid",
    "Solution": "Invalid mchid."
  },
  {
    "Error Code": "72031",
    "Error Description": "invalid params",
    "Solution": "Parameter error. The request may contain invalid parameter names or parameter values that failed backend validation."
  },
  {
    "Error Code": "72035",
    "Error Description": "biz reject insert",
    "Solution": "The fiscal e-receipt has been rejected. If the order_id has been used as a parameter to call the rejection API, using this order_id for card insertion will result in this error."
  },
  {
    "Error Code": "72036",
    "Error Description": "invoice is busy",
    "Solution": "The status of the fiscal e-receipt is being modified. Please try again later."
  },
  {
    "Error Code": "72038",
    "Error Description": "invoice order never auth",
    "Solution": "The order is not authorized. This may be due to a mismatch between the s_pappid of the Finance Bureau, the appid of the collection unit, and the order_id."
  },
  {
    "Error Code": "72039",
    "Error Description": "invoice must be lock first",
    "Solution": "The order is not locked."
  },
  {
    "Error Code": "72040",
    "Error Description": "invoice pdf error",
    "Solution": "Invalid PDF. Please provide a valid PDF."
  },
  {
    "Error Code": "72042",
    "Error Description": "billing_code and billing_no repeated",
    "Solution": "Duplicate receipt number and receipt code."
  },
  {
    "Error Code": "72043",
    "Error Description": "billing_code or billing_no size error",
    "Solution": "Incorrect receipt number and receipt code."
  },
  {
    "Error Code": "72044",
    "Error Description": "scan text out of time",
    "Solution": "Timeout for the invoice title QR code."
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
