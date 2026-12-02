# Submit Card Payment

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: nontaxmicropay

After submitting the payment request, WeChat returns the payment result synchronously. If the interface returns a system failure, wait 5 seconds and retry the call to check the return code. If the result indicates the user is in the process of entering a password, you may periodically (recommended interval: 10 seconds) retry the call to this interface until a clear success, failure, or timeout (recommended timeout: 30 seconds) is returned.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/nontax/micropay?access_token=ACCESS_TOKEN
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
    "Parameter": "appid",
    "Type": "string",
    "Required": "Yes",
    "Description": "appid"
  },
  {
    "Parameter": "bank_id",
    "Type": "string",
    "Required": "No",
    "Description": "Bank ID (the globally unique ID assigned by the WeChat Non-Tax Platform). If not specified, a random bank will be selected from the configured bank list. If not filled, the production environment is used by default; it must be specified for the testing environment."
  },
  {
    "Parameter": "bank_account",
    "Type": "string",
    "Required": "No",
    "Description": "Split settlement bank account (Not required if the split settlement mechanism is not used)."
  },
  {
    "Parameter": "mch_id",
    "Type": "string",
    "Required": "No",
    "Description": "Specifies funds settlement to \u0000INLINECODE_2\u0000. Settlement can only be made to \u0000INLINECODE_3\u0000s bound under \u0000INLINECODE_4\u0000. If not specified, one will be automatically selected from the \u0000INLINECODE_5\u0000s bound under \u0000INLINECODE_6\u0000."
  },
  {
    "Parameter": "desc",
    "Type": "string",
    "Required": "Yes",
    "Description": "Description (Service name)"
  },
  {
    "Parameter": "fee",
    "Type": "number",
    "Required": "Yes",
    "Description": "Total amount (in cents)"
  },
  {
    "Parameter": "user_name",
    "Type": "string",
    "Required": "No",
    "Description": "User name"
  },
  {
    "Parameter": "items",
    "Type": "object",
    "Required": "Yes",
    "Description": "Payment sub-item details"
  },
  {
    "Parameter": "payment_notice_create_time",
    "Type": "number",
    "Required": "Yes",
    "Description": "Payment notice creation time (Timestamp, in seconds)"
  },
  {
    "Parameter": "payment_expire_date",
    "Type": "string",
    "Required": "No",
    "Description": "Payment expiration date, format YYYYMMDD"
  },
  {
    "Parameter": "payment_notice_no",
    "Type": "string",
    "Required": "No",
    "Description": "Payment notice number (Either the payment notice number or the order number must be provided. If there is no payment notice number, provide the order number)."
  },
  {
    "Parameter": "order_no",
    "Type": "string",
    "Required": "No",
    "Description": "Order number. (Either the payment notice number or the order number must be provided. If there is no payment notice number, provide the order number)."
  },
  {
    "Parameter": "department_code",
    "Type": "string",
    "Required": "Yes",
    "Description": "Collected unit code"
  },
  {
    "Parameter": "department_name",
    "Type": "string",
    "Required": "Yes",
    "Description": "Collected unit name"
  },
  {
    "Parameter": "payment_notice_type",
    "Type": "number",
    "Required": "No",
    "Description": "Notice type"
  },
  {
    "Parameter": "region_code",
    "Type": "string",
    "Required": "Yes",
    "Description": "Administrative division code"
  },
  {
    "Parameter": "auth_code",
    "Type": "string",
    "Required": "Yes",
    "Description": "Barcode payment authorization code. The device reads the barcode or QR code information from the user's WeChat (Note: User card barcode rule: 18 pure digits, starting with 10, 11, 12, 13, 14, or 15)."
  },
  {
    "Parameter": "order_id",
    "Type": "string",
    "Required": "No",
    "Description": "Order number (Fill in if an order number was returned in a previous request)."
  }
]
```

### Body.items `Object Payload`

Payment sub-item details

```json
[
  {
    "Parameter": "no",
    "Type": "number",
    "Required": "Yes",
    "Description": "Item number, e.g., 1, 2, 3"
  },
  {
    "Parameter": "item_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Item code"
  },
  {
    "Parameter": "item_name",
    "Type": "string",
    "Required": "Yes",
    "Description": "Item name"
  },
  {
    "Parameter": "overdue",
    "Type": "number",
    "Required": "No",
    "Description": "Late fee (in cents)"
  },
  {
    "Parameter": "penalty",
    "Type": "number",
    "Required": "No",
    "Description": "Penalty amount (in cents)"
  },
  {
    "Parameter": "fee",
    "Type": "number",
    "Required": "Yes",
    "Description": "Amount (Includes late fee and penalty amount, in cents)"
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
    "Description": "Return code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Return code description"
  },
  {
    "Parameter": "order_id",
    "Type": "string",
    "Description": "Order number"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
    "appid": "wx5f6e43071809a9dd",
    "bank_id": "test_bank_id",
    "bank_account": "",
    "desc": "Test Certificate Issuance Payment",
    "fee": 1,
    "user_name": "*San Qiang",
    "items": [
        {
            "no": 1,
            "item_id": "000001",
            "item_name": "Test Certificate Issuance Payment 1",
            "overdue": 0,
            "fee": 1
        },
        {
            "no": 2,
            "item_id": "000002",
            "item_name": "Test Certificate Issuance Payment 2",
            "overdue": 0,
            "fee": 0
        }
	],
    "payment_notice_create_time": 1500967298,
    "payment_expire_date": "20190102",
    "payment_notice_no": " 08111639088",
    "department_code": "118610002",
    "department_name": "Test Collection Unit",
    "region_code": "440000",
    "auth_code": " 134971951305811268"
}
```

Response Example

``` json
{
    "errcode": 0,
    "errmsg": "ok",
    "order_id": "AQAA_UjjdbLiUjMKDJ7fvb4AAAAA"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The \u0000INLINECODE_9\u0000 is invalid or not the most recently obtained \u0000INLINECODE_10\u0000. Please verify the validity of the \u0000INLINECODE_11\u0000."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "Certified Only",
    "Official Account": "Certified Only",
    "Service Account": "Certified Only"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
