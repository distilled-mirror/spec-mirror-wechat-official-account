# Publish configured QR code rules

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: qrcodeJumpPublish

You must first call the [Add QR Code Rule](api_qrcodejumpadd) interface, and then call this interface to publish and activate the QR code rule. After publishing, when a user scans a QR code that matches this rule, they will be redirected to the page specified in the production version of Mini Program.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/wxopen/qrcodejumppublish?access_token=ACCESS_TOKEN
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
    "Description": "QR code rule. If for an Official Account, this is the QR code URL with parameters for the Official Account."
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
  }
]
```

## 4. Notes

### Call Description

- This interface is applicable for publishing configured QR code rules for both "Scan a regular QR code to open Mini Program " and "Scan an Official Account QR code to open Mini Program ".
- Error code 85074:

 1. Check if Mini Program has been released. You can call the [Query Mini Program Version Information](/doc/oplatform/openApi/miniprogram-management/code-management/api_getversioninfo.en.md) interface to confirm if there is an online version. If there is no online version, please [publish](/doc/oplatform/openApi/miniprogram-management/code-management/api_release.en.md) it.

 2. Check if Mini Program service has been suspended. You can call the [Query Mini Program Service Status](/doc/oplatform/openApi/miniprogram-management/code-management/api_getvisitstatus.en.md) interface to confirm the current service status of Mini Program. If it returns that the service is suspended, call the [Set Mini Program Service Status](/doc/oplatform/openApi/miniprogram-management/code-management/api_setvisitstatus.en.md) interface to enable the service for Mini Program. After restoring the service, republish the QR code rule.

### Official Account Call Description

- To call this interface, service providers must first obtain authorization from the Official Account with Permission Set ID 3 ([Permission Sets](/doc/oplatform/Third-party_Platforms/2.0/product/offical_account_authority.en.md)). Otherwise, an error code 61007 will be returned. [Troubleshooting Guide](/doc/oplatform/Third-party_Platforms/2.0/troubleshooting/third_party_authority_instructions_troubleshooting.en.md).
- The Official Account must be associated with Mini Program before calling this interface. If the Official Account has not yet been associated with Mini Program, you can associate it via the [linkMiniprogram](/doc/oplatform/openApi/ams/percentage/api_getshareratio.en.md) interface, or by associating it in the "Official Account [Management Backend](https://mp.weixin.qq.com/) — Advertisements and Services — Mini Program Management".

## 5. Code Example

### 5.1 Publish configured QR code rules for "Scan a regular QR code to open Mini Program "

Request Example

```json
{
  "prefix": "https://weixin.qq.com/qrcodejump"
}
```

Response Example

```json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

### 5.2 Publish configured QR code rules for "Scan an Official Account QR code to open Mini Program "

Request Example

```json
{
  "prefix": "http://weixin.qq.com/q/02P5KzM_xxxxx"
}
```

Response Example

```json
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
    "Error Description": "System busy",
    "Solution": "System busy"
  },
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Normal"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret is incorrect when obtaining access_token, or the access_token is invalid. Please carefully verify the correctness of the AppSecret, or check if you are calling the interface for the correct Official Account."
  },
  {
    "Error Code": "44990",
    "Error Description": "Interface request too frequent",
    "Solution": "Interface request too frequent (exceeds 5 times/second)"
  },
  {
    "Error Code": "45112",
    "Error Description": "System is busy, please try again later",
    "Solution": "Please try again later"
  },
  {
    "Error Code": "85074",
    "Error Description": "Mini Program has not been published",
    "Solution": "Mini Program code must be published before publishing QR code redirection rules"
  },
  {
    "Error Code": "85075",
    "Error Description": "Cannot be configured for personal-type Mini Program",
    "Solution": "Cannot configure QR code rules for personal-type Mini Program"
  },
  {
    "Error Code": "85095",
    "Error Description": "Data anomaly",
    "Solution": "Data anomaly, please delete and re-add"
  },
  {
    "Error Code": "886000",
    "Error Description": "beyond publish count this month",
    "Solution": "The monthly publication limit (100 times) has been reached"
  },
  {
    "Error Code": "886001",
    "Error Description": "System is busy, please try again",
    "Solution": "System is busy, please try again"
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Certified Only)」 account type calls. Other account types cannot call unless otherwise specified.
