# Update Store Information

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: newupdatepoi

This API is used to update store information.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/wxa/update_store?access_token=ACCESS_TOKEN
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
    "Parameter": "poi_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "The store ID returned after the review for adding a store to Mini Program is successful."
  },
  {
    "Parameter": "pic_list",
    "Type": "string",
    "Required": "Yes",
    "Description": "Store images. Multiple images can be passed. This field is a JSON string."
  },
  {
    "Parameter": "contract_phone",
    "Type": "string",
    "Required": "Yes",
    "Description": "Contact phone number"
  },
  {
    "Parameter": "hour",
    "Type": "string",
    "Required": "Yes",
    "Description": "Business hours, in the format 11:11-12:12"
  },
  {
    "Parameter": "card_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "Coupon ID. If no coupon needs to be added, this parameter can be empty. Currently, only membership cards, payment coupons, and card payment coupons are supported. Custom codes are not supported. You must first create a cardid in the WeChat Official Platform coupon backend."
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
    "Description": "Updated information"
  }
]
```

### Res.data `Object Payload`

Updated information

```json
[
  {
    "Parameter": "has_audit_id",
    "Type": "number",
    "Description": "Whether review is required (1 indicates yes, 0 indicates no)"
  },
  {
    "Parameter": "audit_id",
    "Type": "number",
    "Description": "Review ticket ID"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "map_poi_id":"5938314494307741153",
  "poi_id":"472671857",
  "hour":"10:00-21:00",
  "contract_phone":"123456",
  "pic_list":"{\"list\":[\"http://mmbiz.qpic.cn/mmbiz_jpg/tW66AWvE2K4EJxIYOVpiaGOkfg0iayibiaP2xHOChvbmKQD5uh8ymibbEKlTTPmjTdQ8ia43sULLeG1pT2psOfPic4kTw/0?wx_fmt=jpeg\"]}"
}
```

Response Example

``` json
{
  "errcode" : 0,
  "errmsg" : "ok",
  "data" : {
    "has_audit_id":1,
    "audit_id":1111
  }
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System is busy. Please try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret error when obtaining access_token, or invalid access_token. Please verify the correctness of the AppSecret carefully, or check if the API is being called for the appropriate Official Account."
  },
  {
    "Error Code": "40097",
    "Error Description": "invalid args",
    "Solution": "Invalid parameter"
  },
  {
    "Error Code": "65115",
    "Error Description": "poi_id is not exist",
    "Solution": "Store does not exist"
  },
  {
    "Error Code": "65118",
    "Error Description": "store status is invalid",
    "Solution": "The store status does not allow updating"
  },
  {
    "Error Code": "85053",
    "Error Description": "please apply merchant first",
    "Solution": "Please successfully create the store before calling this API"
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
