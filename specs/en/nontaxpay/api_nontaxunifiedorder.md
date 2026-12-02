# Order Payment

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: nontaxunifiedorder

This interface is provided for government departments and agencies to place payment orders.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/nontax/unifiedorder?access_token=ACCESS_TOKEN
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
    "Parameter": "service_id",
    "Type": "number",
    "Required": "No",
    "Description": "Service ID"
  },
  {
    "Parameter": "bank_id",
    "Type": "string",
    "Required": "No",
    "Description": "Bank ID (globally unique ID assigned by the WeChat Non-Taxation Platform). If not specified, a random selection is made from the configured bank list. If not filled, the production environment is used by default; it must be filled for the test environment."
  },
  {
    "Parameter": "bank_account",
    "Type": "string",
    "Required": "No",
    "Description": "Settlement bank account (not required if the settlement mechanism is not used)"
  },
  {
    "Parameter": "mch_id",
    "Type": "string",
    "Required": "No",
    "Description": "Specify fund settlement to mch_id. Settlement is only allowed to mch_ids bound to the bank_id. If not filled, one of the mch_ids bound to the bank_id is automatically selected."
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Required": "No",
    "Description": "User identifier. Not required when trade_type is MWEB; required in other cases."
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
    "Description": "Total amount (unit is cent)"
  },
  {
    "Parameter": "return_url",
    "Type": "string",
    "Required": "No",
    "Description": "The page to redirect to after payment completion on the payment intermediate page (Not required for Mini Program ordering; required for others)"
  },
  {
    "Parameter": "ip",
    "Type": "string",
    "Required": "Yes",
    "Description": "User-side IP"
  },
  {
    "Parameter": "order_no",
    "Type": "string",
    "Required": "No",
    "Description": "Order number. (Either the payment notice number or the order number must be provided. If there is no payment notice number, fill in the order number.)"
  },
  {
    "Parameter": "payment_notice_no",
    "Type": "string",
    "Required": "No",
    "Description": "Payment notice number (Either the payment notice number or the order number must be provided. If there is no payment notice number, fill in the order number.)"
  },
  {
    "Parameter": "department_code",
    "Type": "string",
    "Required": "Yes",
    "Description": "Collecting unit code"
  },
  {
    "Parameter": "department_name",
    "Type": "string",
    "Required": "Yes",
    "Description": "Collecting unit name"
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
    "Description": "Payment notice creation time (timestamp, unit is seconds)"
  },
  {
    "Parameter": "payment_expire_date",
    "Type": "string",
    "Required": "No",
    "Description": "Deadline for payment, format YYYYMMDD"
  },
  {
    "Parameter": "scene",
    "Type": "string",
    "Required": "Yes",
    "Description": "Scene. \"biz\": Official Account \"ctiyservice\": City Service \"miniprogram\": Mini Program"
  },
  {
    "Parameter": "app_appid",
    "Type": "string",
    "Required": "No",
    "Description": "The app's appid, required when ordering via App"
  },
  {
    "Parameter": "trade_type",
    "Type": "string",
    "Required": "No",
    "Description": "Defaults to JSAPI type. Please fill in MWEB for H5 orders not made in the WeChat browser."
  },
  {
    "Parameter": "auto_call_pay",
    "Type": "boolean",
    "Required": "No",
    "Description": "Whether to automatically invoke payment on the payment intermediate page/ Mini Program"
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
    "Description": "Late fee (unit is cent)"
  },
  {
    "Parameter": "penalty",
    "Type": "number",
    "Required": "No",
    "Description": "Penalty amount (unit is cent)"
  },
  {
    "Parameter": "fee",
    "Type": "number",
    "Required": "Yes",
    "Description": "Amount (including late fee and penalty amount, unit is cent)"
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
    "Parameter": "user_name",
    "Type": "string",
    "Description": "User name"
  },
  {
    "Parameter": "fee",
    "Type": "number",
    "Description": "Total amount (unit is cent)"
  },
  {
    "Parameter": "items",
    "Type": "object",
    "Description": "Payment sub-item details"
  },
  {
    "Parameter": "payment_notice_no",
    "Type": "string",
    "Description": "Payment notice number"
  },
  {
    "Parameter": "department_code",
    "Type": "string",
    "Description": "Collecting unit code"
  },
  {
    "Parameter": "department_name",
    "Type": "string",
    "Description": "Collecting unit name"
  },
  {
    "Parameter": "payment_notice_type",
    "Type": "number",
    "Description": "Notice type"
  },
  {
    "Parameter": "region_code",
    "Type": "string",
    "Description": "Administrative division code"
  },
  {
    "Parameter": "payment_notice_create_time",
    "Type": "number",
    "Description": "Payment notice creation time (timestamp, unit is seconds)"
  },
  {
    "Parameter": "payment_expire_date",
    "Type": "string",
    "Description": "Deadline for payment, format YYYYMMDD"
  }
]
```

### Res.items `Object Payload`

Payment sub-item details

```json
[
  {
    "Parameter": "no",
    "Type": "number",
    "Description": "Item number, e.g., 1, 2, 3"
  },
  {
    "Parameter": "item_id",
    "Type": "string",
    "Description": "Item code"
  },
  {
    "Parameter": "item_name",
    "Type": "string",
    "Description": "Item name"
  },
  {
    "Parameter": "overdue",
    "Type": "number",
    "Description": "Late fee (unit is cent)"
  },
  {
    "Parameter": "penalty",
    "Type": "number",
    "Description": "Penalty amount (unit is cent)"
  },
  {
    "Parameter": "fee",
    "Type": "number",
    "Description": "Amount (including late fee and penalty amount, unit is cent)"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "appid":"wx5f6e43071809a9dd",
  "service_id": 123,
  "bank_id":"470690268",
  "payment_notice_no":"440204190185356",
  "department_code":"143605002004",
  "payment_notice_type":1,
  "region_code":"440000"
}
```

Response Example

``` json
{
  "department_code":"143605002004",
  "department_name":"Shaoguan Public Security Bureau Traffic Police Detachment Urban No.1 Brigade",
  "errcode":0,
  "errmsg":"Notice not paid",
  "fee":20000,
  "items":[
    {
      "fee":20000,
      "item_id":"103050101200",
      "item_name":"Traffic violation fine",
      "no":1,
      "overdue":0
    }
  ],
  "payment_notice_create_time":1508806661,
  "payment_notice_no":"440204190185356",
  "payment_notice_type":1,
  "region_code":"440000",
  "user_name":"Ye * Mei"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System busy, please ask the developer to wait and try again."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "access_token is invalid or not the most recently obtained access_token. Please ask the developer to verify the validity of access_token."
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
