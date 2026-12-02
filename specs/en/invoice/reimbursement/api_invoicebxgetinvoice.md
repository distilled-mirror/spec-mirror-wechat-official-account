# Query Reimbursement Invoice Information

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: invoicebxgetinvoice

After obtaining the user's selected and submitted electronic invoice identifier parameters in the previous step, the reimbursing party can use this interface to query the structured information of the electronic invoice and obtain the invoice PDF file.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/card/invoice/reimburse/getinvoiceinfo?access_token=ACCESS_TOKEN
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

None

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "card_id",
    "Type": "string",
    "Description": "Invoice ID"
  },
  {
    "Parameter": "begin_time",
    "Type": "number",
    "Description": "The start time of the invoice validity period"
  },
  {
    "Parameter": "end_time",
    "Type": "number",
    "Description": "The end time of the invoice validity period"
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Description": "User identifier"
  },
  {
    "Parameter": "type",
    "Type": "string",
    "Description": "The type of the invoice, such as Guangdong VAT General Invoice"
  },
  {
    "Parameter": "payee",
    "Type": "string",
    "Description": "The payee of the invoice"
  },
  {
    "Parameter": "detail",
    "Type": "string",
    "Description": "Invoice details"
  },
  {
    "Parameter": "user_info",
    "Type": "object",
    "Description": "The main information visible to the user on the invoice face"
  }
]
```

### Res.user_info `Object Payload`

The main information visible to the user on the invoice face

```json
[
  {
    "Parameter": "fee",
    "Type": "number",
    "Description": "The amount of the invoice, in fen"
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Description": "The header of the invoice"
  },
  {
    "Parameter": "billing_time",
    "Type": "number",
    "Description": "The issuance time of the invoice, as a 10-digit timestamp (UTC+8)"
  },
  {
    "Parameter": "billing_no",
    "Type": "string",
    "Description": "The invoice number; for Digital Electronic Invoices, pass a 20-digit invoice number"
  },
  {
    "Parameter": "billing_code",
    "Type": "string",
    "Description": "The invoice code; for Digital Electronic Invoices, the invoice code is empty"
  },
  {
    "Parameter": "info",
    "Type": "objarray",
    "Description": "Item details structure"
  },
  {
    "Parameter": "fee_without_tax",
    "Type": "number",
    "Description": "Amount excluding tax, in fen"
  },
  {
    "Parameter": "tax",
    "Type": "number",
    "Description": "Tax amount, in fen"
  },
  {
    "Parameter": "pdf_url",
    "Type": "string",
    "Description": "The PDF_URL corresponding to this invoice"
  },
  {
    "Parameter": "trip_pdf_ur",
    "Type": "string",
    "Description": "The URL corresponding to other consumption receipt attachments, such as itinerary or bank statements"
  },
  {
    "Parameter": "check_code",
    "Type": "string",
    "Description": "Check code, located at the top right of the invoice PDF, under the issuance date; for Digital Electronic Invoices, the invoice check code is empty"
  },
  {
    "Parameter": "buyer_number",
    "Type": "string",
    "Description": "Buyer's taxpayer identification number"
  },
  {
    "Parameter": "buyer_address_and_phone",
    "Type": "string",
    "Description": "Buyer's address and phone number"
  },
  {
    "Parameter": "buyer_bank_account",
    "Type": "string",
    "Description": "Buyer's bank and account number"
  },
  {
    "Parameter": "seller_number",
    "Type": "string",
    "Description": "Seller's taxpayer identification number"
  },
  {
    "Parameter": "seller_address_and_phone",
    "Type": "string",
    "Description": "Seller's address and phone number"
  },
  {
    "Parameter": "seller_bank_account",
    "Type": "string",
    "Description": "Seller's bank and account number"
  },
  {
    "Parameter": "remarks",
    "Type": "string",
    "Description": "Remarks, located at the bottom right of the invoice"
  },
  {
    "Parameter": "cashier",
    "Type": "string",
    "Description": "Payee, located at the bottom left of the invoice"
  },
  {
    "Parameter": "maker",
    "Type": "string",
    "Description": "Issuer, located at the bottom of the invoice"
  },
  {
    "Parameter": "reimburse_status",
    "Type": "string",
    "Description": "Invoice reimbursement status"
  }
]
```

">

### Res.user_info.info(Array) `Object Payload`

Item details structure

```json
[
  {
    "Parameter": "name",
    "Type": "string",
    "Description": "The name of the item"
  },
  {
    "Parameter": "num",
    "Type": "number",
    "Description": "The quantity of the item"
  },
  {
    "Parameter": "unit",
    "Type": "string",
    "Description": "The unit of the item, such as piece"
  },
  {
    "Parameter": "price",
    "Type": "number",
    "Description": "The unit price of the item"
  }
]
```

## 4. Notes

The invoice status codes and their meanings are as follows:
|Status	|Meaning|
|---|---|
|INVOICE_REIMBURSE_INIT|Initial invoice status, not locked, can be submitted for reimbursement|
|INVOICE_REIMBURSE_LOCK|	Invoice is locked, cannot be submitted for reimbursement again|
|INVOICE_REIMBURSE_CLOSURE|	Invoice has been written off and removed from the user's card package|

## 5. Code Example

Request Example

``` json
{
    "card_id": "pjZ8Yt7KKEXWMpETmwG2ZZxX2m6E",
    "encrypt_code": "O/mPnGTpBu22a1szmK2 "
}
```

Response Example

``` json
{
	"errcode": 0,
	"errmsg": "ok",
  "user_info": {
      "fee": 123,
      "title": "Guan Ge Invoice",
      "billing_time": 1504085973,
      "billing_no": "1504085973",
      "billing_code": "aabbccdd",
      "info": [
          {
              "name": "Toothpaste",
              "num": 3,
              "unit": "piece",
              "price": 10000
          }
      ],
      "fee_without_tax": 2345, 
      "tax": 123, 
      "detail": "Item", 
      "pdf_url": "http://pdfurl", 
      "reimburse_status": "INVOICE_REIMBURSE_INIT", 
      "order_id": "1504085935", 
      "check_code": "check_code", 
      "buyer_number": "buyer_number"
  }, 
  "card_id": "pjZ8Yt7KKEXWMpETmwG2ZZxX2m6E", 
  "openid": "oZI8Fj8L63WugQsljlzzfCcw3AkQ", 
  "type": "Guangdong Province VAT General Invoice", 
  "payee": "Test-Payee", 
  "detail": "detail"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "ok or in a normal state",
    "Solution": "ok means transitioning from an abnormal state to a normal state; in a normal state means it was already normal"
  },
  {
    "Error Code": "72015",
    "Error Description": "unauthorized create invoice",
    "Solution": "No permission to operate the invoice"
  },
  {
    "Error Code": "72017",
    "Error Description": "invalid invoice title",
    "Solution": "Invoice header mismatch"
  },
  {
    "Error Code": "72023",
    "Error Description": "invoice has been lock by others",
    "Solution": "Invoice has been locked by another Official Account"
  },
  {
    "Error Code": "72024",
    "Error Description": "invoice status error",
    "Solution": "Invoice status error"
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
