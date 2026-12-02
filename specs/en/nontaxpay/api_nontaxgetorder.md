# Retrieve Bill Payment Order Details

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: nontaxgetorder

This API is used to retrieve bill payment order details

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/nontax/getorder?access_token=ACCESS_TOKEN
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
    "Parameter": "order_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Order ID"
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
    "Parameter": "appid",
    "Type": "string",
    "Description": "appid"
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Description": "User identifier"
  },
  {
    "Parameter": "order_id",
    "Type": "string",
    "Description": "Order number"
  },
  {
    "Parameter": "create_time",
    "Type": "number",
    "Description": "Order creation time (timestamp, in seconds)"
  },
  {
    "Parameter": "pay_finish_time",
    "Type": "number",
    "Description": "Order payment success time (timestamp, in seconds)"
  },
  {
    "Parameter": "desc",
    "Type": "string",
    "Description": "Description (Service name)"
  },
  {
    "Parameter": "fee",
    "Type": "number",
    "Description": "Total amount (unit is fen)"
  },
  {
    "Parameter": "fee_type",
    "Type": "number",
    "Description": "Currency: 1: CNY, 2: USD"
  },
  {
    "Parameter": "trans_id",
    "Type": "string",
    "Description": "Payment transaction ID"
  },
  {
    "Parameter": "status",
    "Type": "number",
    "Description": "Overall order status: 1: Not paid; 3 or 4: Payment successful; 5: Refunded; 6: Refunding; 12: Auto-closed due to timeout without payment (If partial refund only refunds part of the amount, the overall order status remains unchanged. It only changes to Refunded when the full amount is refunded)"
  },
  {
    "Parameter": "bank_id",
    "Type": "string",
    "Description": "Bank ID (Globally unique ID assigned by WeChat Non-Tax Platform)"
  },
  {
    "Parameter": "bank_name",
    "Type": "string",
    "Description": "Bank name"
  },
  {
    "Parameter": "bank_account",
    "Type": "string",
    "Description": "Bank account number"
  },
  {
    "Parameter": "refund_finish_time",
    "Type": "number",
    "Description": "Refund completion time (timestamp, in seconds)"
  },
  {
    "Parameter": "refund_reason",
    "Type": "string",
    "Description": "Refund reason"
  },
  {
    "Parameter": "refund_order_id",
    "Type": "string",
    "Description": "Refund order number"
  },
  {
    "Parameter": "refund_out_id",
    "Type": "string",
    "Description": "External order number passed during refund"
  },
  {
    "Parameter": "payment_notice_no",
    "Type": "string",
    "Description": "Payment notice number (Returned based on the parameters in the order request)"
  },
  {
    "Parameter": "order_no",
    "Type": "string",
    "Description": "Order number (Returned based on the parameters in the order request)"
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
    "Parameter": "items",
    "Type": "object",
    "Description": "Payment sub-item details"
  },
  {
    "Parameter": "bill_type_code",
    "Type": "string",
    "Description": "Receipt type code"
  },
  {
    "Parameter": "bill_no",
    "Type": "string",
    "Description": "Receipt number"
  },
  {
    "Parameter": "payment_info_source",
    "Type": "number",
    "Description": "Receivable source: 1: Finance, 2: Government department"
  },
  {
    "Parameter": "partial_refund_info",
    "Type": "object",
    "Description": "Partial refund information"
  },
  {
    "Parameter": "notify_history",
    "Type": "object",
    "Description": "Notification history"
  },
  {
    "Parameter": "scene",
    "Type": "string",
    "Description": "Scene. \"biz\": WeChat Official Account, \"ctiyservice\": City Service, \"miniprogram\": Mini Program, \"offline\": Offline QR code, \"pc\": PC, \"app\": Mobile App, \"other\": Other"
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
    "Description": "Late fee (unit is fen)"
  },
  {
    "Parameter": "penalty",
    "Type": "number",
    "Description": "Penalty amount (unit is fen)"
  },
  {
    "Parameter": "fee",
    "Type": "number",
    "Description": "Amount (Includes late fee and penalty amount, unit is fen)"
  }
]
```

### Res.partial_refund_info `Object Payload`

Partial refund information

```json
[
  {
    "Parameter": "refund_order_id",
    "Type": "string",
    "Description": "Refund order number"
  },
  {
    "Parameter": "refund_reason",
    "Type": "string",
    "Description": "Refund reason"
  },
  {
    "Parameter": "refund_fee",
    "Type": "number",
    "Description": "Refund amount (unit is fen)"
  },
  {
    "Parameter": "refund_finish_time",
    "Type": "number",
    "Description": "Refund completion time (timestamp, in seconds)"
  },
  {
    "Parameter": "refund_out_id",
    "Type": "string",
    "Description": "External order number passed during refund"
  },
  {
    "Parameter": "refund_status",
    "Type": "number",
    "Description": "Refund status; 5: Refunded; 6: Refunding"
  }
]
```

### Res.notify_history `Object Payload`

Notification history

```json
[
  {
    "Parameter": "appid",
    "Type": "string",
    "Description": "Third-party AppID"
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Description": "Third-party name"
  },
  {
    "Parameter": "notify_detail",
    "Type": "object",
    "Description": "Notification details (First and last notification)"
  },
  {
    "Parameter": "notify_cnt",
    "Type": "number",
    "Description": "Number of notifications"
  }
]
```

### Res.notify_history.notify_detail `Object Payload`

Notification details (First and last notification)

```json
[
  {
    "Parameter": "notify_time",
    "Type": "number",
    "Description": "Notification time (timestamp, in seconds)"
  },
  {
    "Parameter": "ret",
    "Type": "number",
    "Description": "WeChat backend notification total return code"
  },
  {
    "Parameter": "ret_errmsg",
    "Type": "string",
    "Description": "WeChat backend notification total return message"
  },
  {
    "Parameter": "cost_time",
    "Type": "number",
    "Description": "Duration (unit is milliseconds)"
  },
  {
    "Parameter": "wxnontaxstr",
    "Type": "string",
    "Description": "Random string for a single request appended to URL parameters"
  },
  {
    "Parameter": "status",
    "Type": "number",
    "Description": "Order status; 3 or 4: Payment successful; 5: Refunded"
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Description": "URL for third-party to receive notifications"
  },
  {
    "Parameter": "errcode",
    "Type": "number",
    "Description": "Third-party return code; 0 – Success; 210 – Data format error; 232 – Payment notice already paid; 236 – Payment not allowed at this bank; 298 – Decryption failed; 299 – System error; 300 – Signature error"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Third-party return message. If not empty, it indicates the error reason"
  },
  {
    "Parameter": "third_resp",
    "Type": "string",
    "Description": "Third-party response"
  },
  {
    "Parameter": "third_resp_data",
    "Type": "string",
    "Description": "Decrypted data from third-party response"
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
  "order_id": "AQCAGxwqp6-aBeIKDJ7fvb6x3dZt",
}
```

Response Example

``` json
{
    "errcode": 0,
    "errmsg": "ok",
    "appid": "wx5f6e43071809a9dd",
    "openid": "ont-9vjAcIdSU-LgB7ubALAVJO9U",
    "order_id": "AQCAGxwqp6-aBeIKDJ7fvb6x3dZt",
    "create_time": 1508847678,
    "pay_finish_time": 0,
    "desc": "Test certificate payment",
    "fee": 1,
    "fee_type": 1,
    "trans_id": "",
    "status": 12,
    "bank_id": "test_bank_id",
    "bank_name": "Test_Bank",
    "bank_account": "6215385809487657",
    "refund_finish_time": 0,
    "items": [
        {
            "no": 1,
            "item_id": "000001",
            "item_name": "Test certificate payment 1",
            "overdue": 0,
            "fee": 1
        },
        {
            "no": 2,
            "item_id": "000002",
            "item_name": "Test certificate payment 2",
            "overdue": 0,
            "fee": 0
        }
    ],
    "bill_type_code": "",
    "bill_no": "",
    "payment_info_source": 2,
    "payment_notice_no": "08111639088",
    "department_code": "118610002",
    "department_name": "Test collecting unit",
    "payment_notice_type": 1,
    "region_code": "440000",
    "notify_history": [
            {
                "appid": "wx5f6e43071809a9dd",
                "name": "Test Finance",
                "notify_detail": [
                    {
                        "notify_time": 1524023367,
                        "ret": 0,
                        "cost_time": 39,
                        "wxnontaxstr": "2ba37f90d155d390",
                        "status": 3,
                        "errcode": 0,
                        "errmsg": ""
                    }
                ],
                "notify_cnt": 1
            },
            {
                "appid": "wxefd0818f53b9b82f",
                "name": "Test Government Department",
                "notify_detail": [
                    {
                        "notify_time": 1524023367,
                        "ret": 0,
                        "cost_time": 20,
                        "wxnontaxstr": "f7ad824e08ac4bc5",
                        "status": 3,
                        "errcode": 0,
                        "errmsg": ""
                    }
                ],
                "notify_cnt": 1
            },
            {
                "appid": "wxf1bfa94c33668abf",
                "name": "Test Bank",
                "notify_detail": [
                    {
                        "notify_time": 1524023367,
                        "ret": 0,
                        "cost_time": 18,
                        "wxnontaxstr": "2e628b6f1e3e9bf3",
                        "status": 3,
                        "errcode": 0,
                        "errmsg": ""
                    }
                ],
                "notify_cnt": 1
            }
        ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "ok or in a normal state",
    "Solution": "ok indicates a transition from abnormal to normal; in a normal state indicates it was originally normal"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "access_token is invalid or not the latest obtained access_token. Developers should verify the validity of the access_token"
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
