# Add Store

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: addentityshop

This API is used to add a new store.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/wxa/add_store?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 8-10, 13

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
    "Parameter": "map_poi_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "The location point ID obtained from Tencent Maps, which is the \u0000INLINECODE_2\u0000 field returned by the \u0000INLINECODE_3\u0000 API."
  },
  {
    "Parameter": "pic_list",
    "Type": "string",
    "Required": "Yes",
    "Description": "Store images. Multiple images can be provided. The field value is a JSON string."
  },
  {
    "Parameter": "contract_phone",
    "Type": "string",
    "Required": "Yes",
    "Description": "Contact phone number."
  },
  {
    "Parameter": "hour",
    "Type": "string",
    "Required": "Yes",
    "Description": "Business hours. Format: 11:11-12:12."
  },
  {
    "Parameter": "credential",
    "Type": "string",
    "Required": "Yes",
    "Description": "Business qualification certificate number."
  },
  {
    "Parameter": "company_name",
    "Type": "string",
    "Required": "No",
    "Description": "Entity name. If reusing the official account entity, \u0000INLINECODE_4\u0000 should be left empty. If not reusing the official account entity, \u0000INLINECODE_5\u0000 should be the specific entity name."
  },
  {
    "Parameter": "card_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Card and coupon ID. This parameter can be left empty if no card or coupon is added. Currently, only membership cards, payment coupons, and card payment coupons are supported. Custom codes are not supported. You must first create the card ID in the card and coupon backend of the Official Platform."
  },
  {
    "Parameter": "qualification_list",
    "Type": "array",
    "Required": "No",
    "Description": "Relevant supporting documents. The temporary material \u0000INLINECODE_6\u0000 is required only when not reusing the official account entity. Supports 0 to 5 \u0000INLINECODE_7\u0000s, for example: \u0000INLINECODE_8\u0000 or \u0000INLINECODE_9\u0000."
  },
  {
    "Parameter": "poi_id",
    "Type": "string",
    "Required": "No",
    "Description": "If migrating a store from Store Management to Store Mini Program, this field must be filled in."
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
  },
  {
    "Parameter": "data",
    "Type": "object",
    "Description": "Newly added information"
  }
]
```

### Res.data `Object Payload`

Newly added information

```json
[
  {
    "Parameter": "audit_id",
    "Type": "number",
    "Description": "Audit ID"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "poi_id": "",
  "map_poi_id": "2880741500279549033",
  "pic_list":"{\"list\":[\"http://mmbiz.qpic.cn/mmbiz_jpg/tW66AWvE2K4EJxIYOVpiaGOkfg0iayibiaP2xHOChvbmKQD5uh8ymibbEKlTTPmjTdQ8ia43sULLeG1pT2psOfPic4kTw/0?wx_fmt=jpeg\"]}",
  "contract_phone": "1111222222",
  "credential": "22883878-0",
  "qualification_list": "RTZgKZ386yFn5kQSWLTxe4bqxwgzGBjs3OE02cg9CVQk1wRVE3c8fjUFX7jvpi-P"
}
```

Response Example

``` json
{
  "errcode" : 0,
  "errmsg" : "ok",
  "data" : {
    "audit_id":111
  }
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret error when retrieving access_token, or invalid access_token. Please verify the correctness of the AppSecret or check if you are calling the API for the correct official account."
  },
  {
    "Error Code": "85038",
    "Error Description": "store has added",
    "Solution": "Do not add duplicate stores."
  },
  {
    "Error Code": "85039",
    "Error Description": "store has added by others",
    "Solution": "Information for this store status cannot be retrieved."
  },
  {
    "Error Code": "85040",
    "Error Description": "store has added by yourseld",
    "Solution": "This store is already bound; no need to bind it again."
  },
  {
    "Error Code": "85041",
    "Error Description": "credential has used",
    "Solution": "This business qualification has already been added; do not add it again."
  },
  {
    "Error Code": "85042",
    "Error Description": "nearby reach limit",
    "Solution": "The number of nearby locations has reached the limit; no further additions are allowed."
  },
  {
    "Error Code": "85054",
    "Error Description": "poi_id is null",
    "Solution": "Since Store Mini Program has not been upgraded successfully, you need to fill in \u0000INLINECODE_12\u0000 to migrate the store."
  },
  {
    "Error Code": "85055",
    "Error Description": "map_poi_id is invalid",
    "Solution": "Invalid \u0000INLINECODE_13\u0000."
  },
  {
    "Error Code": "85056",
    "Error Description": "mediaid is invalid",
    "Solution": "Invalid temporary \u0000INLINECODE_14\u0000."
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
