# Create a fiscal e-ticket template

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: notaxinvoicecreatecard

The Finance Bureau can use this API to help revenue collecting units create a fiscal e-ticket template. One Finance Bureau can be associated with multiple revenue collecting units. The same revenue collecting unit uses the same card_id, while different revenue collecting units use different card_ids.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/nontax/createbillcard?access_token=ACCESS_TOKEN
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
    "Parameter": "base_info",
    "Type": "object",
    "Required": "Yes",
    "Description": "Fiscal e-ticket information"
  },
  {
    "Parameter": "payee",
    "Type": "string",
    "Required": "Yes",
    "Description": "Full name of the payee (issuer), displayed in the fiscal e-ticket details."
  }
]
```

### Body.base_info `Object Payload`

Fiscal e-ticket information

```json
[
  {
    "Parameter": "logo_url",
    "Type": "string",
    "Required": "Yes",
    "Description": "Finance Bureau logo. Please refer to the upload image API."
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
    "Description": "Error message"
  },
  {
    "Parameter": "card_id",
    "Type": "string",
    "Description": "Ticket card_id"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
    "invoice_info" : {
        "payee" : "Test non-tax ticket",
        "base_info" : {
            "logo_url": : "http://mmbiz.qpic.cn/mmbiz/iaL1LJM1mF9aRKPZJkmG8xXhiaHqkKSVMMWeN3hLut7X7hicFNjakmxibMLGWpXrEXB33367o7zHN0CwngnQY7zb7g/0"
        }
    }
}
```

Response Example

``` json
{
    "errcode": 0, 
    "errmsg": "ok", 
    "card_id": "pjZ8Yt9WoOePThU0NfUKz5-tBEWU"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or is not the most recently obtained access_token. Please verify the validity of the access_token.\nEND"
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
