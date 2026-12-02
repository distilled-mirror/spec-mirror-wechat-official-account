# Query Accounts Receivable Information

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: nontaxqueryfee

This API is provided for government departments to query accounts receivable information.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/nontax/queryfee?access_token=ACCESS_TOKEN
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
    "Required": "Yes",
    "Description": "Service ID"
  },
  {
    "Parameter": "bank_id",
    "Type": "string",
    "Required": "No",
    "Description": "Bank ID (a globally unique ID assigned by the WeChat Non-Tax Platform). If not specified, a bank will be randomly selected from the configured bank list."
  },
  {
    "Parameter": "payment_notice_no",
    "Type": "string",
    "Required": "Yes",
    "Description": "Payment Notice Number"
  },
  {
    "Parameter": "department_code",
    "Type": "string",
    "Required": "Yes",
    "Description": "Collecting Unit Code"
  },
  {
    "Parameter": "payment_notice_type",
    "Type": "number",
    "Required": "No",
    "Description": "Notice type, 1: Regular notice; 2: Penalty notice"
  },
  {
    "Parameter": "region_code",
    "Type": "string",
    "Required": "Yes",
    "Description": "Administrative Division Code"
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
    "Description": "User Name"
  },
  {
    "Parameter": "fee",
    "Type": "number",
    "Description": "Total amount (unit: cents)"
  },
  {
    "Parameter": "items",
    "Type": "object",
    "Description": "Payment Sub-item Details"
  },
  {
    "Parameter": "payment_notice_no",
    "Type": "string",
    "Description": "Payment Notice Number"
  },
  {
    "Parameter": "department_code",
    "Type": "string",
    "Description": "Collecting Unit Code"
  },
  {
    "Parameter": "department_name",
    "Type": "string",
    "Description": "Collecting Unit Name"
  },
  {
    "Parameter": "payment_notice_type",
    "Type": "number",
    "Description": "Notice Type"
  },
  {
    "Parameter": "region_code",
    "Type": "string",
    "Description": "Administrative Division Code"
  },
  {
    "Parameter": "payment_notice_create_time",
    "Type": "number",
    "Description": "Payment notice creation time (timestamp, unit: seconds)"
  },
  {
    "Parameter": "payment_expire_date",
    "Type": "string",
    "Description": "Payment deadline, format YYYYMMDD"
  }
]
```

### Res.items `Object Payload`

Payment Sub-item Details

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
    "Description": "Item Code"
  },
  {
    "Parameter": "item_name",
    "Type": "string",
    "Description": "Item Name"
  },
  {
    "Parameter": "overdue",
    "Type": "number",
    "Description": "Late payment fee (unit: cents)"
  },
  {
    "Parameter": "penalty",
    "Type": "number",
    "Description": "Additional penalty amount (unit: cents)"
  },
  {
    "Parameter": "fee",
    "Type": "number",
    "Description": "Amount (includes late payment fee and additional penalty amount, unit: cents)"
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
  "department_name":"Shaoguan Public Security Bureau Traffic Police Detachment Urban Area First Team",
  "errcode":0,
  "errmsg":"Notice not paid",
  "fee":20000,
  "items":[
    {
      "fee":20000,
      "item_id":"103050101200",
      "item_name":"Traffic Violation Fine",
      "no":1,
      "overdue":0
    }
  ],
  "payment_notice_create_time":1508806661,
  "payment_notice_no":"440204190185356",
  "payment_notice_type":1,
  "region_code":"440000",
  "user_name":"Ye*Mei"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Incorrect AppSecret when obtaining access_token, or invalid access_token. Please verify the correctness of the AppSecret, or ensure that you are calling the API for the correct Official Account."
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
