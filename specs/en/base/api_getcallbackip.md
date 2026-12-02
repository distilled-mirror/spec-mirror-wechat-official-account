# Obtaining WeChat Push Server IP

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getCallbackIp

This interface is used to obtain the IP address of WeChat's push server (the source address of the WeChat server that sends messages to the developer's server).

If developers need to know the list of WeChat server IP addresses for security or other reasons, so as to implement relevant restrictions, they can use this interface to obtain the list of WeChat server IP addresses or IP range information.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/cgi-bin/getcallbackip?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms to call using [component_access_token](/doc/oplatform/developers/dev/ComponentAccessToken.en.md), and also supports calling on behalf of Merchant call.

- After the service provider obtains any permission set authorization, it can use [authorizer_access_token](/doc/oplatform/developers/dev/AuthorizerAccessToken.en.md) to call on behalf of Merchant, for details please refer to [Third-party Call](/doc/oplatform/Third-party_Platforms/2.0/Before_Develop/call_interface.en.md) documentation.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Description": "API call credential, you can use [access_token](api_getaccesstoken), [component_access_token](/doc/oplatform/openApi/ticket-token/api_getcomponentaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  }
]
```

### Request Body `Request Payload`

None

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "ip_list",
    "Type": "string",
    "Description": "List of WeChat server IP addresses"
  },
  {
    "Parameter": "errcode",
    "Type": "number",
    "Description": "Error codes"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error messages"
  }
]
```

## 4. Notes

1. Since the outbound and inbound IP addresses may change, it is recommended that users request this interface once a day to keep the IP list up to date. To avoid single-point failures, it is strongly advised not to use an old IP list as the access point for `api.weixin.qq.com` for an extended period.
2. When using a fixed IP to access `api.weixin.qq.com`, developers should pay attention to operator compatibility, as cross-operator access may experience packet loss during peak times.
3. Since the outbound and inbound IP addresses may change, it is recommended that users request this interface once a day to keep the IP list up to date. To avoid single-point failures, it is strongly advised not to use an old IP list as the access point for `api.weixin.qq.com` for an extended period.

## 5. Code Example

### 5.1 Successful response

Request Example

``` json
{}
```

Response Example

``` json
{
  "ip_list": [
    "106.55.206.146",
    "106.55.206.211"
  ]
}
```

### 5.2 Error response

Request Example

``` json
{}
```

Response Example

``` json
{
  "errcode": 40013,
  "errmsg": "invalid appid"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40013",
    "Error Description": "invalid appid",
    "Solution": "Invalid AppID"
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
    "Third-party Platform": "〇",
    "Mobile App": "✔",
    "Website App": "✔",
    "Channels Window": "✔",
    "Multi-platform App": "✔"
  }
]
```

- ✔：This account type can call this API。
- 〇：Third-party platforms can use [component_access_token](/doc/oplatform/developers/dev/ComponentAccessToken.en.md) to call. For calling on behalf of Merchant, please refer to the Call Method section。
