# Network Communication Detection

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: callbackCheck

To assist developers in troubleshooting callback connection failures, this network detection API is provided. It performs domain name resolution on the developer's URL and then sends a ping request to all IPs to obtain packet loss rates and latency.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/callback/check?access_token=ACCESS_TOKEN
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

```json
[
  {
    "Parameter": "action",
    "Type": "string",
    "Required": "Yes",
    "Example": "all",
    "Description": "Detection actions: dns (domain name resolution)/ping (ping detection)/all (all)",
    "Enum": "-"
  },
  {
    "Parameter": "check_operator",
    "Type": "string",
    "Required": "Yes",
    "Example": "DEFAULT",
    "Description": "Detection operators: CHINANET (China Telecom)/UNICOM (China Unicom)/CAP (Tencent)/DEFAULT (automatic)",
    "Enum": "CHINANET\nUNICOM\nCAP\nDEFAULT"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "dns",
    "Type": "objarray",
    "Description": "List of DNS resolution results"
  },
  {
    "Parameter": "ping",
    "Type": "objarray",
    "Description": "List of ping detection results"
  }
]
```

">

### Res.dns(Array) `Object Payload`

List of DNS resolution results

```json
[
  {
    "Parameter": "ip",
    "Type": "string",
    "Description": "Resolved IPs"
  },
  {
    "Parameter": "real_operator",
    "Type": "string",
    "Description": "ISP corresponding to each IP"
  }
]
```

">

### Res.ping(Array) `Object Payload`

List of ping detection results

```json
[
  {
    "Parameter": "ip",
    "Type": "string",
    "Description": "IPs used for ping tests; the command executed is ping ip –c 1-w 1 -q"
  },
  {
    "Parameter": "from_operator",
    "Type": "string",
    "Description": "ISP of the ping source, controlled by the check_operator in the request"
  },
  {
    "Parameter": "package_loss",
    "Type": "string",
    "Description": "Ping packet loss rate: 0% indicates no packet loss, 100% indicates complete packet loss. Since only one ping packet is sent, the values can only be 0% or 100%."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "action": "all",
  "check_operator": "DEFAULT"
}
```

Response Example

``` json
{
  "dns": [
    {
      "ip": "111.161.64.40",
      "real_operator": "UNICOM"
    },
    {
      "ip": "111.161.64.48",
      "real_operator": "UNICOM"
    }
  ],
  "ping": [
    {
      "ip": "111.161.64.40",
      "from_operator": "UNICOM",
      "package_loss": "0%",
      "time": "23.079ms"
    },
    {
      "ip": "111.161.64.48",
      "from_operator": "UNICOM",
      "package_loss": "0%",
      "time": "21.434ms"
    }
  ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40201",
    "Error Description": "invalid url",
    "Solution": "Callback URL not set"
  },
  {
    "Error Code": "40202",
    "Error Description": "invalid action",
    "Solution": "Incorrect action parameter"
  },
  {
    "Error Code": "40203",
    "Error Description": "invalid check_operator",
    "Solution": "Incorrect operator parameter"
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
