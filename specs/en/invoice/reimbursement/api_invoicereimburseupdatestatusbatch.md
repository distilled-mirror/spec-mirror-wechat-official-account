# Batch Update Reimbursement Status of Invoices

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: invoicereimburseupdatestatusbatch

The invoice platform can use this API to lock, unlock, and reimburse a specific invoice. Note that the reimbursement status is irreversible. Developers should exercise caution when calling this API.

Note:

1. The reimbursing party must ensure that the status is synchronized to the WeChat side promptly after reimbursement, locking, or unlocking to guarantee that users can use their invoices normally.

2. The batch invoice status update API is a transactional operation. If the update fails for one invoice, the status updates for the other invoices in the list will also fail, and the system will revert to the state before the API call.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/card/invoice/reimburse/updatestatusbatch?access_token=ACCESS_TOKEN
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
    "Parameter": "openid",
    "Type": "string",
    "Required": "Yes",
    "Description": "User OpenID"
  },
  {
    "Parameter": "reimburse_status",
    "Type": "string",
    "Required": "Yes",
    "Description": "Invoice reimbursement status"
  },
  {
    "Parameter": "invoice_list",
    "Type": "objarray",
    "Required": "Yes",
    "Description": "Invoice list"
  }
]
```

">

### Body.invoice_list(Array) `Object Payload`

Invoice list

```json
[
  {
    "Parameter": "card_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Card ID of the invoice card/voucher"
  },
  {
    "Parameter": "encrypt_code",
    "Type": "string",
    "Required": "Yes",
    "Description": "Encrypted code of the invoice card/voucher. Together with the Card ID, it forms the unique identifier for an invoice card/voucher."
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
  }
]
```

## 4. Notes

The invoice status codes and their meanings are as follows:
|Status	|Meaning|
|---|---|
|INVOICE_REIMBURSE_INIT| Invoice initial status: Not locked, ready for reimbursement submission|
|INVOICE_REIMBURSE_LOCK|	Invoice locked: Cannot be submitted for reimbursement again|
|INVOICE_REIMBURSE_CLOSURE|	Invoice settled: Removed from the user's card wallet|

## 5. Code Example

Request Example

``` json
{
    "openid": "{openid}",
    "reimburse_status": "{reimburse_status}",
    "invoice_list":
    [
        {"card_id":"cardid_1","encrypt_code":"encrypt_code_1"},
        {"card_id":"cardid_2","encrypt_code":"encrypt_code_2"}
    ]
}
```

Response Example

``` json
{
    "errcode": 0,
    "errmsg": "ok"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "\u0000INLINECODE_4\u0000 is invalid or not the most recently obtained one. Please verify the validity of the \u0000INLINECODE_5\u0000."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "Certified Only",
    "Official Account": "✔",
    "Service Account": "✔",
    "Mobile App": "✔"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
