# Obtain Authorization Page URL

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: notaxinvoicegetauthurl

This API is used to obtain the authorization page URL, allowing users to redirect to the authorization page.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/nontax/getbillauthurl?access_token=ACCESS_TOKEN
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
    "Parameter": "s_pappid",
    "Type": "String",
    "Required": "Yes",
    "Description": "Finance Bureau ID. This must be provided by the Finance Bureau."
  },
  {
    "Parameter": "order_id",
    "Type": "String",
    "Required": "Yes",
    "Description": "Order ID"
  },
  {
    "Parameter": "money",
    "Type": "Int",
    "Required": "Yes",
    "Description": "Order amount, in cents"
  },
  {
    "Parameter": "timestamp",
    "Type": "Int",
    "Required": "Yes",
    "Description": "Timestamp"
  },
  {
    "Parameter": "source",
    "Type": "String",
    "Required": "Yes",
    "Description": "Invoice source. web: Official Account invoice; app: App invoice"
  },
  {
    "Parameter": "redirect_url",
    "Type": "String",
    "Required": "No",
    "Description": "Redirect page after successful authorization"
  },
  {
    "Parameter": "ticket",
    "Type": "String",
    "Required": "Yes",
    "Description": "Api_ticket. Obtain this by referencing the API to get api_ticket."
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "errcode",
    "Type": "Int",
    "Description": "Error code"
  },
  {
    "Parameter": "errmsg",
    "Type": "String",
    "Description": "Error message"
  },
  {
    "Parameter": "auth_url",
    "Type": "String",
    "Description": "Authorization URL"
  },
  {
    "Parameter": "expire_time",
    "Type": "Int",
    "Description": "Expiration time, in seconds. The authorization URL will expire after a certain period."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
    "s_pappid": "wxabcd",
    "order_id": "1234",
    "money": 11,
    "timestamp": 1474875876,
    "source": "web",
    "redirect_url": "https://mp.weixin.qq.com",
    "ticket": "tttt"
}
```

Response Example

``` json
{
    "errcode": 0, 
    "errmsg": "ok", 
    "auth_url": "http://auth_url",
    "expire_time": 7200
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or not the most recently obtained access_token. Developers should verify the validity of the access_token."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "Need Apply",
    "Service Account": "Need Apply"
  }
]
```

- Need Apply：This account type needs to submit an application for this scenario and pass the review before calling。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
