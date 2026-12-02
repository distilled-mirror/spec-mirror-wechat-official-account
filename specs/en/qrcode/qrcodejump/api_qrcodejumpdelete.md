# Delete Configured QR Code Rule

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: qrcodeJumpDelete

This API is used to delete a configured QR code rule.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/wxopen/qrcodejumpdelete?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 3, 18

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
    "Parameter": "prefix",
    "Type": "string",
    "Required": "Yes",
    "Description": "QR Code Rule"
  },
  {
    "Parameter": "appid",
    "Type": "string",
    "Required": "Yes",
    "Description": "Mini Program appid.\nThis parameter is required only when deleting the QR code rule for \"Scan Official Account QR code to open a Mini Program \"."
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
    "Description": "Return Code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error Message"
  }
]
```

## 4. Notes

### Description
- This API is applicable for deleting the configured QR code rule for "Scan regular QR code to open a Mini Program " and for deleting the configured QR code rule for "Scan Official Account QR code to open a Mini Program ".

### Instructions for Official Accounts

- To call this API, the service provider must first obtain authorization for the permission set with ID 3 from the Official Account. Otherwise, error code 61007 will be returned. [Troubleshooting Guide](/doc/oplatform/Third-party_Platforms/2.0/product/offical_account_authority.en.md)
- The Official Account must be associated with a Mini Program before calling this API. If the Official Account is not yet associated with a Mini Program, you can associate a Mini Program via the Associate Mini Program ([linkMiniprogram](/doc/oplatform/openApi/ams/percentage/api_getshareratio.en.md)) API or through "Official Account Management [Backend](https://mp.weixin.qq.com/) - Advertising and Services - Mini Program Management".

## 5. Code Example

Request Example

``` json
{
  "prefix": "http://weixin.qq.com/q/02P5KzM_xxxxx",
  "appid": "wxe5f52902cf4de896"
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
    "Error Code": "-1",
    "Error Description": "System Busy",
    "Solution": "System Busy"
  },
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  },
  {
    "Error Code": "44990",
    "Error Description": "API request rate is too high (exceeds 5 times/second)",
    "Solution": "API request rate is too high"
  },
  {
    "Error Code": "85075",
    "Error Description": "can not access",
    "Solution": "Individual-type Mini Program cannot configure QR code rules"
  },
  {
    "Error Code": "886001",
    "Error Description": "System busy, please try again",
    "Solution": "System Busy"
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Certified Only)」 account type calls. Other account types cannot call unless otherwise specified.
