# Obtaining Stable API Call Credentials

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getStableAccessToken

This interface is used to retrieve a globally unique backend API call credential (Access Token). The token is valid for 7,200 seconds. However, this interface is separate from [getAccessToken](api_getaccesstoken) and more stable. It is recommended to use this interface instead. Developers should store it properly. For usage guidelines, please refer to [this document](/doc/oplatform/developers/dev/AccessToken.en.md).

There are two call modes:
1. Normal mode: Repeated calls to this interface within the validity period of the `access_token` will not update the `access_token`. This mode is used in most scenarios.
2. Forced refresh mode: This will invalidate the previously obtained `access_token` and return a new one.

- If using [Cloud Development](/miniprogram/dev/wxcloudservice/wxcloud/basis/getting-started.en.md), you can use [Cloud Calls](/doc/service/api/apimanage/api_clearapiquota.en.md) to manage `access_token` calls without maintenance.
- If using [Cloud Hosting](/miniprogram/dev/wxcloudservice/wxcloudrun/src/basic/intro.en.md), you can also use [WeChat Token/Open API Service](/doc/oplatform/openApi/ams/open/api_agencycheckcanopenpublisher.en.md) to manage `access_token` calls without maintenance.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/stable_token
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API does not support third-party platform calls.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

None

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
    "Description": "The unique credential for the account, namely AppID. Click here to view [how to obtain an AppID](/doc/oplatform/developers/dev/appid.en.md)."
  },
  {
    "Parameter": "secret",
    "Type": "string",
    "Required": "Yes",
    "Description": "The unique credential key, namely AppSecret. Click here to view [how to obtain an AppSecret](/doc/oplatform/developers/dev/appid.en.md)."
  },
  {
    "Parameter": "force_refresh",
    "Type": "boolean",
    "Required": "No",
    "Description": "The default value is false. 1. When force_refresh = false, it is in normal call mode, and repeated calls to this interface within the validity period of the \u0000INLINECODE_7\u0000 will not update the \u0000INLINECODE_8\u0000. 2. When force_refresh = true, it is in forced refresh mode, which will invalidate the previously obtained \u0000INLINECODE_9\u0000 and return a new one."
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
    "Description": "Credential validity period, in seconds. Currently, it is within 7,200 seconds."
  }
]
```

## 4. Notes

1. The call credentials obtained through [getAccessToken](api_getaccesstoken) are completely separate and do not affect each other.
2. This interface only supports `POST` requests.
3. The call frequency limit for this interface is 10,000 times per minute, with a daily limit of 500,000 times.
4. The `access_token` must have at least 512 characters in storage space.
5. The forced refresh mode is limited to 20 times per day, with a 30-second interval required.
6. In normal mode, the platform will update the `access_token` 5 minutes in advance.

## 5. Code Example

### 5.1 Obtain Token without Forced Refresh (Do not pass force_refresh; the default value is false)

Request Example

```
POST https://api.weixin.qq.com/cgi-bin/stable_token
```

```json
{
    "grant_type": "client_credential",
    "appid": "APPID",
    "secret": "APPSECRET"
}
```

Response Example

```json 
{
    "access_token":"ACCESS_TOKEN",
    "expires_in":7200
}
```

### 5.2 Obtain Token without Forced Refresh (Set force_refresh to false):

Request Example

```json
{
    "grant_type": "client_credential",
    "appid": "APPID",
    "secret": "APPSECRET",
    "force_refresh": false
} 
``` 

Response Example

```json
{
    "access_token":"ACCESS_TOKEN",
    "expires_in":345 // If it is still valid, the previous token will be returned along with the remaining validity time
} 
```

### 5.3 Use the forced refresh mode with caution. A minimum interval of 30 seconds is required for consecutive uses.

Request Example

```
POST https://api.weixin.qq.com/cgi-bin/stable_token
```

```json 
{
    "grant_type": "client_credential",
    "appid": "APPID",
    "secret": "APPSECRET",
    "force_refresh": true
} 
``` 

Response Example

```json 
{
    "access_token":"ACCESS_TOKEN",
    "expires_in":7200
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
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "ok"
  },
  {
    "Error Code": "40002",
    "Error Description": "invalid grant_type",
    "Solution": "Invalid credential type"
  },
  {
    "Error Code": "40013",
    "Error Description": "invalid appid",
    "Solution": "Invalid AppID. Please check the correctness of the AppID, avoiding special characters and paying attention to case sensitivity."
  },
  {
    "Error Code": "40125",
    "Error Description": "invalid appsecret",
    "Solution": "Invalid appsecret. Please check the correctness of the appsecret."
  },
  {
    "Error Code": "40164",
    "Error Description": "invalid ip  not in whitelist",
    "Solution": "Add the IP address to the IP whitelist list."
  },
  {
    "Error Code": "41002",
    "Error Description": "appid missing",
    "Solution": "Missing appid parameter"
  },
  {
    "Error Code": "41004",
    "Error Description": "appsecret missing",
    "Solution": "Missing secret parameter"
  },
  {
    "Error Code": "43002",
    "Error Description": "require POST method",
    "Solution": "A POST request is required."
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "The call exceeds the daily frequency limit. You can call the clear_quota interface to restore the call quota."
  },
  {
    "Error Code": "45011",
    "Error Description": "api minute-quota reach limit  mustslower  retry next minute",
    "Solution": "The API is called too frequently. Please try again later."
  },
  {
    "Error Code": "89503",
    "Error Description": "This call requires administrator confirmation. Please wait patiently.",
    "Solution": ""
  },
  {
    "Error Code": "89506",
    "Error Description": "The call request from this IP has been rejected by the public account administrator. Please try again after 24 hours. It is recommended to communicate with the administrator before making the call.",
    "Solution": ""
  },
  {
    "Error Code": "89507",
    "Error Description": "The call request from this IP has been rejected by the public account administrator. Please try again after 1 hour. It is recommended to communicate with the administrator before making the call.",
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
