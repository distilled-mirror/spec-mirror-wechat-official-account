# Obtaining API Call Credentials

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getAccessToken

This interface is used to obtain a globally unique background API call credential (Access Token). The token is valid for 7,200 seconds. Developers should keep it securely. For usage guidelines, please refer to [this document](/doc/oplatform/developers/dev/AccessToken.en.md).

It is recommended to use [obtaining a stable version of API call credentials](api_getstableaccesstoken).

- If using [Cloud Development](/miniprogram/dev/wxcloudservice/wxcloud/basis/getting-started.en.md), you can use [cloud calls](/doc/service/api/apimanage/api_clearapiquota.en.md) for maintenance-free access_token calls.
- If using [Cloud Hosting](/miniprogram/dev/wxcloudservice/wxcloudrun/src/basic/intro.en.md), you can also use [WeChat Token/Open API Service](/doc/oplatform/openApi/ams/open/api_agencycheckcanopenpublisher.en.md) for maintenance-free access_token calls.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/cgi-bin/token?appid=AppID&secret=AppSecret&grant_type=client_credential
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
    "Parameter": "appid",
    "Type": "string",
    "Required": "Yes",
    "Example": "AppID",
    "Description": "The unique credential of the account, which is the AppID. Click here to view [how to obtain the AppID](/doc/oplatform/developers/dev/appid.en.md)"
  },
  {
    "Parameter": "secret",
    "Type": "string",
    "Required": "Yes",
    "Example": "AppSecret",
    "Description": "The unique credential key, which is the AppSecret. Click here to view [how to obtain the AppSecret](/doc/oplatform/developers/dev/appid.en.md)"
  },
  {
    "Parameter": "grant_type",
    "Type": "string",
    "Required": "Yes",
    "Example": "client_credential",
    "Description": "Enter client_credential"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "grant_type",
    "Type": "string",
    "Required": "Yes",
    "Description": "Enter client_credential"
  },
  {
    "Parameter": "appid",
    "Type": "string",
    "Required": "Yes",
    "Description": "The unique credential for the account, namely AppID. Click here to view [how to obtain AppID](/doc/oplatform/developers/dev/appid.en.md)."
  },
  {
    "Parameter": "secret",
    "Type": "string",
    "Required": "Yes",
    "Description": "The unique credential key, namely AppSecret. Click here to view [how to obtain AppSecret](/doc/oplatform/developers/dev/appid.en.md)."
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Description": "The obtained credentials"
  },
  {
    "Parameter": "expires_in",
    "Type": "number",
    "Description": "Credential validity period, in seconds. Currently, it must be within 7,200 seconds."
  }
]
```

## 4. Notes

1. The `Access Tokens` for different application types are isolated from each other and can only be used to call interfaces specific to their respective application types.
2. `AppSecret` is the key used by the account to access background `API` interfaces. Developers should keep it securely to prevent account misuse due to leakage.
3. If there is no need to use `AppSecret` for an extended period, developers can freeze it to enhance account security.
4. Once `AppSecret` is frozen, developers cannot use it to obtain `Access Token` (the interface will return error code 40243). This does not affect the normal use of basic account functions, third-party authorized background interface calls, or cloud development background interface calls.
5. Developers can unfreeze `AppSecret` at any time.

For information on how to obtain AppID and AppSecret, as well as how to freeze/unfreeze `AppSecret`, please refer to [this document](/doc/oplatform/developers/dev/appid.en.md).

## 5. Code Example

Request Example

```bash
GET https://api.weixin.qq.com/cgi-bin/token?grant_type=client_credential&appid=APPID&secret=APPSECRET
```

Response Example

```json
{
  "access_token": "ACCESS_TOKEN",
  "expires_in": 7200
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "The system is busy. Please try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "An error occurred with AppSecret when obtaining access_token, or the access_token is invalid. Please verify the correctness of AppSecret or ensure that you are calling the interface for the correct public account."
  },
  {
    "Error Code": "40002",
    "Error Description": "invalid grant_type",
    "Solution": "The credential type is invalid."
  },
  {
    "Error Code": "40013",
    "Error Description": "invalid appid",
    "Solution": "The AppID is invalid. Please check its correctness, avoiding special characters and paying attention to case sensitivity."
  },
  {
    "Error Code": "40125",
    "Error Description": "The secret is invalid.",
    "Solution": "Please verify the correctness of the secret, avoiding special characters and paying attention to case sensitivity."
  },
  {
    "Error Code": "40164",
    "Error Description": "The IP address used to call the interface is not in the allowlist.",
    "Solution": "Please add the IP address to the interface allowlist."
  },
  {
    "Error Code": "40243",
    "Error Description": "AppSecret has been frozen. Please unfreeze it before making another call.",
    "Solution": "Click here to view [how to unfreeze AppSecret](/doc/oplatform/developers/dev/appid.en.md)."
  },
  {
    "Error Code": "41004",
    "Error Description": "appsecret missing",
    "Solution": "The secret parameter is missing."
  },
  {
    "Error Code": "50004",
    "Error Description": "Using the token interface is prohibited.",
    "Solution": ""
  },
  {
    "Error Code": "50007",
    "Error Description": "The account has been frozen.",
    "Solution": ""
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "✔",
    "Official Account": "✔",
    "Service Account": "✔",
    "Mini Game": "✔",
    "WeChat Shop": "✔",
    "Alliance Agency": "✔",
    "Influencer": "✔",
    "Shop Supplier": "✔",
    "Mobile App": "✔",
    "Website App": "✔",
    "Channels Window": "✔",
    "Multi-platform App": "✔"
  }
]
```

- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
