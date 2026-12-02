# Get Mass Messaging Speed

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getSpeed

This API is used to retrieve the mass messaging speed.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/message/mass/speed/get?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 7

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

None

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "speed",
    "Type": "number",
    "Description": "The level of mass messaging speed."
  },
  {
    "Parameter": "realspeed",
    "Type": "number",
    "Description": "The actual mass messaging speed. Unit: 10,000/minute."
  }
]
```

## 4. Notes

The relationship between `speed` and `realspeed` is as follows:

| speed | realspeed |
| ----- | --------- |
| 0     | 800k/minute |
| 1     | 600k/minute |
| 2     | 450k/minute |
| 3     | 300k/minute |
| 4     | 100k/minute |

## 5. Code Example

Request Example

``` json
{
    "speed":3
}
```

Response Example

``` json
{
    "speed":3,
    "realspeed":15
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "45083",
    "Error Description": "The set \u0000INLINECODE_5\u0000 parameter is not within the range of 0 to 4.",
    "Solution": "Please adjust the value of \u0000INLINECODE_6\u0000."
  },
  {
    "Error Code": "45084",
    "Error Description": "The \u0000INLINECODE_7\u0000 parameter is not set.",
    "Solution": "Please set \u0000INLINECODE_8\u0000."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "Certified Only",
    "Service Account": "Certified Only"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
