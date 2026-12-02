# Retrieve User Basic Information

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: userInfo

After a follower interacts with the Official Account via messages, the Official Account can obtain the follower's OpenID (the encrypted WeChat ID, unique for each user to each Official Account. For different Official Accounts, the same user's OpenID is different).

You can use this API to retrieve the user's basic information, including language and subscription time, based on the OpenID.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/cgi-bin/user/info?access_token=ACCESS_TOKEN&openid=o6_bmjrPTlm6_2sgVt7hMZOPfL2M&lang=zh_CN
```

### Cloud Call

- Call Method: officialAccount.user.getInfo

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
    "Example": "ACCESS_TOKEN",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md), [authorizer_access_token](/doc/oplatform/openApi/ticket-token/api_getauthorizeraccesstoken.en.md)"
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Required": "Yes",
    "Example": "o6_bmjrPTlm6_2sgVt7hMZOPfL2M",
    "Description": "Identifier for a regular user, unique to the current Official Account"
  },
  {
    "Parameter": "lang",
    "Type": "string",
    "Required": "No",
    "Example": "zh_CN",
    "Description": "Returns the country/region language version"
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
    "Parameter": "subscribe",
    "Type": "number",
    "Description": "Identifier for whether the user has subscribed to the Official Account. A value of 0 indicates that the user has not subscribed to the Official Account, and other information cannot be retrieved."
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Description": "Identifier for the user, unique to the current Official Account"
  },
  {
    "Parameter": "language",
    "Type": "string",
    "Description": "[Note: This field is no longer provided] The user's language. Simplified Chinese is zh_CN"
  },
  {
    "Parameter": "subscribe_time",
    "Type": "timestamp",
    "Description": "User subscription time, as a timestamp. If the user has subscribed multiple times, the last subscription time is retrieved"
  },
  {
    "Parameter": "unionid",
    "Type": "string",
    "Description": "This field only appears if the user has bound the Official Account to a WeChat Open Platform account."
  },
  {
    "Parameter": "remark",
    "Type": "string",
    "Description": "Remarks for followers set by the Official Account operator. The Official Account operator can add remarks for followers in the user management interface of the WeChat Official Platform"
  },
  {
    "Parameter": "groupid",
    "Type": "number",
    "Description": "The group ID the user belongs to (compatible with the legacy user grouping API)"
  },
  {
    "Parameter": "tagid_list",
    "Type": "array",
    "Description": "List of tag IDs assigned to the user"
  },
  {
    "Parameter": "subscribe_scene",
    "Type": "string",
    "Description": "Returns the source channel of the user's subscription: ADD_SCENE_SEARCH Official Account search, ADD_SCENE_ACCOUNT_MIGRATION Official Account migration, ADD_SCENE_PROFILE_CARD Business card sharing, ADD_SCENE_QR_CODE Scanning QR code, ADD_SCENE_PROFILE_LINK Name click in article page, ADD_SCENE_PROFILE_ITEM Menu in top right of article page, ADD_SCENE_PAID Subscription after payment, ADD_SCENE_WECHAT_ADVERTISEMENT WeChat Ads, ADD_SCENE_REPRINT Reprint by others, ADD_SCENE_LIVESTREAM Channels livestream, ADD_SCENE_CHANNELS Channels, ADD_SCENE_WXA Mini Program subscription, ADD_SCENE_OTHERS Others"
  },
  {
    "Parameter": "qr_scene",
    "Type": "number",
    "Description": "QR code scanning scenario (customized by developer)"
  },
  {
    "Parameter": "qr_scene_str",
    "Type": "string",
    "Description": "QR code scanning scenario description (customized by developer)"
  }
]
```

## 4. Notes

If developers have needs to unify user accounts across multiple Official Accounts, or between Official Accounts and mobile applications, they must bind the Official Account on the WeChat Open Platform (open.weixin.qq.com) before utilizing the UnionID mechanism to meet the above requirements.

Developers can retrieve basic user information using the OpenID. Note specifically that if developers have multiple mobile applications, web applications, and Official Accounts, they can use the unionid in the retrieved user basic information to distinguish the uniqueness of users, as long as the mobile applications, web applications, and Official Accounts are under the same WeChat Open Platform account, the user's unionid is unique. In other words, for the same user, the unionid is the same across different applications under the same WeChat Open Platform.

Starting from June 8, 2020, the user subscription source "WeChat Ads (ADD_SCENE_WECHAT_ADVERTISEMENT)" has been separated from "Others (ADD_SCENE_OTHERS)". After December 27, 2021, avatar and nickname information will no longer be output.

## 5. Code Example

### 5.1 Normal request

Request Example

``` json
{
  "access_token": "ACCESS_TOKEN",
  "openid": "o6_bmjrPTlm6_2sgVt7hMZOPfL2M"
}
```

Response Example

``` json
{
  "subscribe": 1,
  "openid": "o6_bmjrPTlm6_2sgVt7hMZOPfL2M",
  "language": "zh_CN",
  "subscribe_time": 1382694957,
  "unionid": "o6_bmasdasdsad6_2sgVt7hMZOPfL",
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
```

### 5.2 Error request

Request Example

``` json
{
  "access_token": "ACCESS_TOKEN",
  "openid": "o6_bmjrPTlm6_2sgVt7hMZOPfL2M"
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
    "Solution": "System is busy. Please try again later"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Error with AppSecret when retrieving access_token, or invalid access_token. Please carefully verify the correctness of the AppSecret, or check whether the API is being called for the appropriate Official Account"
  },
  {
    "Error Code": "40003",
    "Error Description": "invalid openid",
    "Solution": "Invalid OpenID error"
  },
  {
    "Error Code": "40013",
    "Error Description": "invalid appid",
    "Solution": "Invalid AppID error"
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
