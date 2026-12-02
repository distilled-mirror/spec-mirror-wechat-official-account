# Insert an electronic invoice ticket into the user's WeChat card wallet

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: insertinvoice

This API is called by the invoicing platform or self-built platform Merchant. For authorized invoicing requests, the invoicing platform can use this API to generate an invoice ticket and add it to the user's WeChat card wallet.

Note: If the authorization page is initiated by Merchant, while the action of inserting the card and delivering the invoice is performed by the invoicing platform, Merchant must send the identifiers required for the WeChat card wallet and the `order_id` to the invoicing platform within the invoicing request.

Note: You must use the `s_pappid` of the invoicing platform's Official Account obtained when previously calling the `get s_pappid` API to invoke this interface. Otherwise, it will cause an error and result in a failed card insertion.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/card/invoice/insert?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 8, 26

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
    "Parameter": "order_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Invoice \u0000INLINECODE_5\u0000, which is the order number for the user's authorization to issue the invoice from Merchant."
  },
  {
    "Parameter": "card_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Invoice \u0000INLINECODE_6\u0000."
  },
  {
    "Parameter": "appid",
    "Type": "string",
    "Required": "Yes",
    "Description": "The \u0000INLINECODE_7\u0000 used for authorizing this order number, usually the Merchant \u0000INLINECODE_8\u0000."
  },
  {
    "Parameter": "card_ext",
    "Type": "object",
    "Required": "Yes",
    "Description": "Specific invoice content."
  }
]
```

### Body.card_ext `Object Payload`

Specific invoice content.

```json
[
  {
    "Parameter": "nonce_str",
    "Type": "string",
    "Required": "Yes",
    "Description": "Random string to prevent duplication."
  },
  {
    "Parameter": "user_card",
    "Type": "object",
    "Required": "Yes",
    "Description": "User information structure."
  }
]
```

### Body.card_ext.user_card `Object Payload`

User information structure.

```json
[
  {
    "Parameter": "invoice_user_data",
    "Type": "object",
    "Required": "Yes",
    "Description": "User information."
  }
]
```

### Body.card_ext.user_card.invoice_user_data `Object Payload`

User information.

```json
[
  {
    "Parameter": "fee",
    "Type": "number",
    "Required": "Yes",
    "Description": "Invoice amount, in cents."
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Required": "Yes",
    "Description": "Invoice title."
  },
  {
    "Parameter": "billing_time",
    "Type": "number",
    "Required": "Yes",
    "Description": "Invoice issuance time, as a 10-digit timestamp (UTC+8)."
  },
  {
    "Parameter": "billing_no",
    "Type": "string",
    "Required": "Yes",
    "Description": "Invoice number. For digital electronic invoices, pass a 20-digit invoice number."
  },
  {
    "Parameter": "billing_code",
    "Type": "string",
    "Required": "Yes",
    "Description": "Invoice code. For digital electronic invoices, the invoice code is empty."
  },
  {
    "Parameter": "info",
    "Type": "objarray",
    "Required": "No",
    "Description": "Product details structure."
  },
  {
    "Parameter": "fee_without_tax",
    "Type": "number",
    "Required": "Yes",
    "Description": "Amount excluding tax, in cents."
  },
  {
    "Parameter": "tax",
    "Type": "number",
    "Required": "Yes",
    "Description": "Tax amount, in cents."
  },
  {
    "Parameter": "s_pdf_media_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "After uploading the invoice PDF file to the WeChat Invoice Platform, an \u0000INLINECODE_12\u0000 is generated for the invoice. This \u0000INLINECODE_13\u0000 can be directly used to associate the invoice PDF with the invoice ticket."
  },
  {
    "Parameter": "s_trip_pdf_media_id",
    "Type": "string",
    "Required": "No",
    "Description": "PDF files of other consumption attachments, such as itineraries or settlement statements."
  },
  {
    "Parameter": "check_code",
    "Type": "string",
    "Required": "Yes",
    "Description": "Verification code. Located in the top right corner of the invoice PDF, under the issuance date. For digital electronic invoices, the verification code is empty."
  },
  {
    "Parameter": "buyer_number",
    "Type": "string",
    "Required": "No",
    "Description": "Purchaser's taxpayer identification number."
  },
  {
    "Parameter": "buyer_address_and_phone",
    "Type": "string",
    "Required": "No",
    "Description": "Purchaser's address and phone number."
  },
  {
    "Parameter": "buyer_bank_account",
    "Type": "string",
    "Required": "No",
    "Description": "Purchaser's bank account and account number."
  },
  {
    "Parameter": "seller_number",
    "Type": "string",
    "Required": "No",
    "Description": "Seller's taxpayer identification number."
  },
  {
    "Parameter": "seller_address_and_phone",
    "Type": "string",
    "Required": "No",
    "Description": "Seller's address and phone number."
  },
  {
    "Parameter": "seller_bank_account",
    "Type": "string",
    "Required": "No",
    "Description": "Seller's bank account and account number."
  },
  {
    "Parameter": "remarks",
    "Type": "string",
    "Required": "No",
    "Description": "Remarks, located in the bottom right corner of the invoice."
  },
  {
    "Parameter": "cashier",
    "Type": "string",
    "Required": "No",
    "Description": "Payee, located in the bottom left corner of the invoice."
  },
  {
    "Parameter": "maker",
    "Type": "string",
    "Required": "No",
    "Description": "Issuer, located at the bottom of the invoice."
  }
]
```

">

### Body.card_ext.user_card.invoice_user_data.info(Array) `Object Payload`

Product details structure.

```json
[
  {
    "Parameter": "name",
    "Type": "string",
    "Required": "Yes",
    "Description": "Item name."
  },
  {
    "Parameter": "num",
    "Type": "number",
    "Required": "No",
    "Description": "Item quantity."
  },
  {
    "Parameter": "unit",
    "Type": "string",
    "Required": "No",
    "Description": "Item unit, e.g., pieces."
  },
  {
    "Parameter": "price",
    "Type": "number",
    "Required": "Yes",
    "Description": "Item unit price."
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
    "Description": "Error code."
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error message."
  },
  {
    "Parameter": "code",
    "Type": "string",
    "Description": "Invoice code."
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Description": "\u0000INLINECODE_16\u0000 of the user who received the invoice."
  },
  {
    "Parameter": "unionid",
    "Type": "string",
    "Description": "This field appears only after the user binds the Official Account to a WeChat Open Platform account."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
	"order_id": "111163",
	"card_ext": {
		"nonce_str": "j!Re1WxaHv",
		"user_card": {
			"invoice_user_data": {
				"info": [
					{
						"price": 10000,
						"num": 3,
						"name": "Toothpaste",
						"unit": "pieces"
					}
				],
				"billing_no": "4545145712",
				"billing_code": "4541212454512",
				"billing_time": "1468306058",
				"tax": 123,
				"s_pdf_media_id": "s_pdf_media_id_abc123",
				"fee": 123,
				"title": "Example Invoice Title",
				"fee_without_tax": 2345,
				"buyer_number": "123456789012345678"
			}
		}
	},
	"card_id": "pjZ8Yt9WoOePThU0NfUKz5-tBEWU",
	"appid": "wxc0b84a53ed8e8d29"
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
    "Solution": "\u0000INLINECODE_17\u0000 is invalid or not the most recently obtained one. Developers should verify the validity of the \u0000INLINECODE_18\u0000."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "✔",
    "Service Account": "✔"
  }
]
```

- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
