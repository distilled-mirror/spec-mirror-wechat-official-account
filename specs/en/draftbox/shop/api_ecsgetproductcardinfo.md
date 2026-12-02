# Get the DOM structure of a product card

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: ecsgetproductcardinfo

This API is used to obtain the DOM structure required to insert a product card into an article.

Note: The range of supported card types varies by article type.
- Image message: Supports small card, text link, and bar card.
- Rich media message: Supports large card, small card, and text link.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/channels/ec/service/product/getcardinfo?access_token=ACCESS_TOKEN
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
    "Parameter": "product_id",
    "Type": "string",
    "Required": "Yes",
    "Example": "1000000000",
    "Description": "Product ID."
  },
  {
    "Parameter": "article_type",
    "Type": "string",
    "Required": "Yes",
    "Example": "newspic",
    "Description": "Article type. Currently supported: Image message (newspic) and Rich media message (news)."
  },
  {
    "Parameter": "card_type",
    "Type": "number",
    "Required": "Yes",
    "Example": "2",
    "Description": "Card type. Currently supported: Large card (0), Small card (1), Text link (2), and Bar card (3)."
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
    "Parameter": "product_key",
    "Type": "string",
    "Description": "Product key. Required for inserting product cards in certain article types."
  },
  {
    "Parameter": "DOM",
    "Type": "string",
    "Description": "DOM structure of the product card. Required for inserting product cards in most article types."
  }
]
```

## 4. Notes

If the call is successful, errcode will be 0. In case of an error, WeChat returns an error code and other details. Please refer to the error code to look up the specific error message.

product_key and DOM are returned only in requests for article types and card types that require these fields.

## 5. Code Example

Request Example

``` json
{
  "product_id": "1000000000",
  "article_type": "newspic",
  "card_type": 2
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "product_key": "PRODUCT_KEY",
  "DOM": "DOM"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success."
  },
  {
    "Error Code": "10170001",
    "Error Description": "Invalid product ID.",
    "Solution": ""
  },
  {
    "Error Code": "10170002",
    "Error Description": "Unsupported article type.",
    "Solution": ""
  },
  {
    "Error Code": "10170003",
    "Error Description": "Unsupported card type.",
    "Solution": ""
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
