# Draft Box Toggle Settings

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: draft_switch

This API has been deprecated. The Draft Box and Publishing features have been fully released. There is no need to configure or query the toggle status.

This API is used to set or query the status of the Draft Box and Publishing features.

1. During the internal testing period, the feature will be gradually rolled out, and any user may have it automatically enabled;
2. Once this toggle is enabled, the action is irreversible. In other words, it cannot be turned off once turned on;
3. During the internal testing period, regardless of whether the toggle is enabled, both the legacy Graphic and Text Material API and the new Draft Box and Publishing APIs can be used normally;
4. After the internal testing period ends, all users will have the feature automatically enabled, meaning the Draft Box and Publishing features will be available to all users. This toggle, along with the legacy Graphic and Text Material API, will subsequently be taken offline.

#### Additional Notes

Since the Draft Box and Publishing features are still in the internal testing phase, if an Official Account is not covered by the grayscale rollout, it may not be able to access these features. To address this issue, we have implemented the following toggle based on the APIs mentioned above: when an Official Account enables this toggle, its Graphic and Text Material Library in the Official Account Platform backend (mp.weixin.qq.com) will be upgraded to a Draft Box, and the Publishing feature will become available in the backend.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/draft/switch?access_token=ACCESS_TOKEN&checkonly=1
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 11, 100

- After the service provider obtains one of the permission set authorizations, it can use [authorizer_access_token](/doc/oplatform/developers/dev/AuthorizerAccessToken.en.md) to call on behalf of Merchant, for details please refer to [Third-party Call](/doc/oplatform/Third-party_Platforms/2.0/Before_Develop/call_interface.en.md) documentation.

## 2. Request Parameters

### Query Parameters `Query String Parameters`

```json
[
  {
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Example": "ACCESS_TOKEN",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  },
  {
    "Parameter": "checkonly",
    "Type": "number",
    "Required": "No",
    "Example": "1",
    "Description": "Pass 1 when only checking the status"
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
    "Parameter": "errcode",
    "Type": "number",
    "Description": "Error Code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error Message"
  },
  {
    "Parameter": "is_open",
    "Type": "number",
    "Description": "Returned only when errcode==0 (i.e., the call is successful). 0 indicates that the toggle is off, and 1 indicates that it has been successfully turned on (or is already on)."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

### 5.1 Set Toggle Status

Request Example

``` bash
https://api.weixin.qq.com/cgi-bin/draft/switch?access_token=ACCESS_TOKEN
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

### 5.2 Query Toggle Status

Request Example

``` bash
https://api.weixin.qq.com/cgi-bin/draft/switch?access_token=ACCESS_TOKEN&checkonly=1
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "is_open": 0
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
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
