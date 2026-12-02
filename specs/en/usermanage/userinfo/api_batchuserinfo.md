# Batch Retrieve Basic User Information

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: batchUserinfo

This interface is used to batch retrieve basic user information. A maximum of 100 records can be fetched per request.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/user/info/batchget?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.user.batchGetInfo

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 2, 100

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
    "Parameter": "user_list",
    "Type": "objarray",
    "Required": "Yes",
    "Description": "User list"
  }
]
```

">

### Body.user_list(Array) `Object Payload`

User list

```json
[
  {
    "Parameter": "openid",
    "Type": "string",
    "Required": "Yes",
    "Example": "otvxTs4dckWG7imySrJd6jSi0CWE",
    "Description": "User identifier, unique for the current Official Account; must be the openid of a user who has already followed the Official Account"
  },
  {
    "Parameter": "lang",
    "Type": "string",
    "Required": "No",
    "Example": "zh_CN",
    "Description": "Country/region language version. zh_CN for Simplified Chinese, zh_TW for Traditional Chinese, en for English. The default is zh_CN"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "user_info_list",
    "Type": "objarray",
    "Description": "User list"
  }
]
```

">

### Res.user_info_list(Array) `Object Payload`

User list

```json
[
  {
    "Parameter": "subscribe",
    "Type": "number",
    "Description": "Whether the user has subscribed to this Official Account. A value of 0 indicates the user has not followed the Official Account, and no other information can be retrieved."
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Description": "User identifier, unique for the current Official Account"
  },
  {
    "Parameter": "nickname",
    "Type": "string",
    "Description": "**Note: This field is no longer provided** User nickname"
  },
  {
    "Parameter": "sex",
    "Type": "number",
    "Description": "**Note: This field is no longer provided** User gender. A value of 1 indicates male, 2 indicates female, and 0 indicates unknown"
  },
  {
    "Parameter": "language",
    "Type": "string",
    "Description": "**Note: This field is no longer provided** User language. Simplified Chinese is zh_CN"
  },
  {
    "Parameter": "city",
    "Type": "string",
    "Description": "**Note: This field is no longer provided** City filled in by the user in their profile"
  },
  {
    "Parameter": "province",
    "Type": "string",
    "Description": "**Note: This field is no longer provided** Province filled in by the user in their profile"
  },
  {
    "Parameter": "country",
    "Type": "string",
    "Description": "**Note: This field is no longer provided** Country, e.g., CN for China"
  },
  {
    "Parameter": "headimgurl",
    "Type": "string",
    "Description": "**Note: This field is no longer provided** User avatar. The last number represents the size of the square avatar (options: 0, 46, 64, 96, 132; 0 represents a 640*640 square avatar). This field is empty if the user has no avatar. If the user changes their avatar, the original avatar URL will become invalid."
  },
  {
    "Parameter": "subscribe_time",
    "Type": "number",
    "Description": "User follow time, represented as a timestamp. If the user has followed multiple times, the most recent follow time is used"
  },
  {
    "Parameter": "unionid",
    "Type": "string",
    "Description": "This field only appears after the user has bound the Official Account to a WeChat Open Platform account. See: Retrieve User Personal Information (UnionID Mechanism)"
  },
  {
    "Parameter": "remark",
    "Type": "string",
    "Description": "Remark added by the Official Account operator for the follower. Operators can add remarks for followers in the WeChat Official Platform user management interface"
  },
  {
    "Parameter": "groupid",
    "Type": "number",
    "Description": "Group ID the user belongs to (temporarily compatible with the legacy user group API)"
  },
  {
    "Parameter": "tagid_list",
    "Type": "-",
    "Description": "List of tag IDs assigned to the user"
  },
  {
    "Parameter": "subscribe_scene",
    "Type": "number",
    "Description": "Source channel for user follow. ADD_SCENE_SEARCH: Search in Official Account, ADD_SCENE_ACCOUNT_MIGRATION: Official Account migration, ADD_SCENE_PROFILE_CARD: Business card sharing, ADD_SCENE_QR_CODE: Scan QR code, ADD_SCENE_PROFILE_LINK: Name click within graphic message page, ADD_SCENE_PROFILE_ITEM: Top-right menu in graphic message page, ADD_SCENE_PAID: Follow after payment, ADD_SCENE_WECHAT_ADVERTISEMENT: WeChat Advertisement, ADD_SCENE_REPRINT: Repost by others, ADD_SCENE_LIVESTREAM: WeChat Channels Livestream, ADD_SCENE_CHANNELS: WeChat Channels, ADD_SCENE_WXA: Mini Program Follow, ADD_SCENE_OTHERS: Others"
  },
  {
    "Parameter": "qr_scene",
    "Type": "number",
    "Description": "QR code scanning scenario (developer-defined)"
  },
  {
    "Parameter": "qr_scene_str",
    "Type": "string",
    "Description": "QR code scanning scenario description (developer-defined)"
  }
]
```

## 4. Notes

All openids must belong to users who have already followed the Official Account

## 5. Code Example

### 5.1 Successful request

Request Example

``` json
{
  "user_list": [
    {
      "openid": "otvxTs4dckWG7imySrJd6jSi0CWE",
      "lang": "zh_CN"
    },
    {
      "openid": "otvxTs_JZ6SEiP0imdhpi50fuSZg",
      "lang": "zh_CN"
    }
  ]
}
```

Response Example

``` json
{
  "user_info_list": [
    {
      "subscribe": 1,
      "openid": "otvxTs4dckWG7imySrJd6jSi0CWE",
      "language": "zh_CN",
      "subscribe_time": 1434093047,
      "unionid": "oR5GjjgEhCMJFyzaVZdrxZ2zRRF4",
      "remark": "",
      "groupid": 0,
      "tagid_list": [
        128,
        2
      ],
      "subscribe_scene": "ADD_SCENE_QR_CODE",
      "qr_scene": 98765,
      "qr_scene_str": ""
    }
  ]
}
```

### 5.2 Error request

Request Example

``` json
{
  "user_list": [
    {
      "openid": "otvxTs4dckWG7imySrJd6jSi0CWE",
      "lang": "zh_CN"
    },
    {
      "openid": "otvxTs_JZ6SEiP0imdhpi50fuSZg",
      "lang": "zh_CN"
    }
  ]
}
```

Response Example

``` json
{
  "errcode":40013,
  "errmsg":"invalid appid"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System is busy. Please wait and try again"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Incorrect AppSecret when retrieving access_token, or access_token is invalid. Developers should carefully verify the correctness of the AppSecret, or check if the interface is being called for the correct Official Account"
  },
  {
    "Error Code": "40003",
    "Error Description": "invalid openid",
    "Solution": "User has not followed the Official Account or openid is incorrect"
  },
  {
    "Error Code": "40013",
    "Error Description": "invalid appid",
    "Solution": "Invalid AppID error"
  },
  {
    "Error Code": "40032",
    "Error Description": "invalid openid list size",
    "Solution": "Invalid openid list length"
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
