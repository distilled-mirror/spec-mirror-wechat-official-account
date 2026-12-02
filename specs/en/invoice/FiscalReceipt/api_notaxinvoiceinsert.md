# Insert voucher into user's card package

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: notaxinvoiceinsert

After the issuing entity completes user card insertion authorization, it requests the Finance Bureau to issue a fiscal electronic voucher for a specific order ID. The Finance Bureau must call this API to issue the voucher to the user.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/nontax/insertbill?access_token=ACCESS_TOKEN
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
    "Parameter": "order_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Fiscal electronic voucher order_id"
  },
  {
    "Parameter": "card_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Fiscal electronic voucher card_id"
  },
  {
    "Parameter": "appid",
    "Type": "string",
    "Required": "Yes",
    "Description": "The appid used when authorizing this order ID, usually the appid of the issuing entity."
  },
  {
    "Parameter": "card_ext",
    "Type": "object",
    "Required": "Yes",
    "Description": "Specific content of the fiscal electronic voucher"
  }
]
```

### Body.card_ext `Object Payload`

Specific content of the fiscal electronic voucher

```json
[
  {
    "Parameter": "user_card",
    "Type": "object",
    "Required": "Yes",
    "Description": "User information structure"
  }
]
```

### Body.card_ext.user_card `Object Payload`

User information structure

```json
[
  {
    "Parameter": "fee",
    "Type": "Int",
    "Required": "Yes",
    "Description": "Amount of the fiscal electronic voucher, in cents"
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Required": "Yes",
    "Description": "Paying unit of the fiscal electronic voucher"
  },
  {
    "Parameter": "billing_time",
    "Type": "Int",
    "Required": "Yes",
    "Description": "Issuance time of the fiscal electronic voucher, as a 10-digit timestamp (utc+8)"
  },
  {
    "Parameter": "billing_no",
    "Type": "string",
    "Required": "Yes",
    "Description": "Fiscal electronic voucher code"
  },
  {
    "Parameter": "billing_code",
    "Type": "string",
    "Required": "Yes",
    "Description": "Fiscal electronic voucher number"
  },
  {
    "Parameter": "s_pdf_media_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "After the PDF file of the fiscal electronic voucher is uploaded to the WeChat Fiscal Electronic Voucher Platform, a fiscal electronic voucher s_media_id is generated. This s_media_id can be used directly to issue the fiscal electronic voucher. For upload instructions, refer to \"5. Upload PDF\"."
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
    "Description": "Error message"
  },
  {
    "Parameter": "code",
    "Type": "string",
    "Description": "Fiscal electronic voucher code"
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Description": "User identifier, i.e., the openid of the user who received the fiscal electronic voucher."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
    "order_id" : "1511169724",
    "card_ext" : {
        "user_card" : {
            "invoice_user_data" : {
                "billing_time" : "1511169724",
                "billing_code" : "aabbccdd",
                "billing_no" : "1511169724",
                "s_pdf_media_id" : "s_pdf_media_id",
                "fee" : 123,
                "title" : "Invoice from Guan Ge"
            }
        }
    },
    "card_id" : "pjZ8Yt7xiy3b9UfffRIA4Tm2xTnw",
    "appid" : "wxc0b84a53ed8e8d29"
}
```

Response Example

``` json
{
    "errcode": 0, 
    "errmsg": "ok", 
    "code": "682xxxx661927", 
    "openid": "ojZ8Ytz4lESxxxx_R1TvB2Kds"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or is not the most recently obtained access_token. Please ensure the validity of the access_token."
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
