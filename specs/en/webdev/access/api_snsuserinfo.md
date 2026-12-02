# Retrieve Authorized User Information

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: snsUserInfo

If the web authorization scope is `snsapi_userinfo`, the developer can retrieve user information using the `access_token` and `openid`.

Note: The frequency limit for this interface is 50,000 requests per minute.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/sns/userinfo?access_token=ACCESS_TOKEN&openid=OPENID&lang=zh_CN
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
    "Parameter": "access_token",
    "Type": "string",
    "Required": "Yes",
    "Example": "-",
    "Description": "API call credential, you can use [access_token](/doc/service/api/base/api_getaccesstoken.en.md)"
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Required": "Yes",
    "Example": "-",
    "Description": "The unique identifier of the user."
  },
  {
    "Parameter": "lang",
    "Type": "string",
    "Required": "No",
    "Example": "zh_CN",
    "Description": "Returns the country, region, and language version: \u0000INLINECODE_4\u0000 for Simplified Chinese, \u0000INLINECODE_5\u0000 for Traditional Chinese, and \u0000INLINECODE_6\u0000 for English."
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
    "Parameter": "openid",
    "Type": "string",
    "Description": "The unique identifier of the user."
  },
  {
    "Parameter": "nickname",
    "Type": "string",
    "Description": "User nickname."
  },
  {
    "Parameter": "sex",
    "Type": "number",
    "Description": "User gender. A value of 1 indicates male, 2 indicates female, and 0 indicates unknown."
  },
  {
    "Parameter": "headimgurl",
    "Type": "string",
    "Description": "User avatar. The last numeric parameter represents the size of the square avatar (options include 0, 46, 64, 96, 132; 0 represents a 640*640 square avatar). This field is empty if the user has no avatar. If the user changes their avatar, the original avatar URL will become invalid."
  },
  {
    "Parameter": "unionid",
    "Type": "string",
    "Description": "This field appears only after the administrator binds the Official Account to the WeChat Open Platform account."
  },
  {
    "Parameter": "province",
    "Type": "string",
    "Description": "The province filled in by the user in their profile."
  },
  {
    "Parameter": "city",
    "Type": "string",
    "Description": "The city filled in by the general user in their profile."
  },
  {
    "Parameter": "country",
    "Type": "string",
    "Description": "Country, e.g., CN for China."
  },
  {
    "Parameter": "privilege",
    "Type": "array",
    "Description": "User privilege information, a JSON array. For example, China Unicom users are marked as \u0000INLINECODE_9\u0000."
  }
]
```

## 4. Notes

There are currently two scopes for web authorization: `snsapi_base` and `snsapi_userinfo`. They are defined as follows:

- `snsapi_base`: Used to obtain the `openid` of the user accessing the page. It performs silent authorization and automatically redirects to the callback page. (No information confirmation popup is displayed. Only the user's `openid` and similar information can be retrieved; nicknames and avatars cannot be obtained.)
- `snsapi_userinfo`: Used to obtain the user's basic information. This type of authorization requires manual user consent. (Since the user has granted consent, the user does not need to follow the Official Account to retrieve their basic information after authorization.)

Therefore, calling this interface requires using an authorization link built with "snsapi_userinfo" and obtaining user consent. Otherwise, an error code 48001 will be returned.

## 5. Code Example

Request Example

``` bash
https://api.weixin.qq.com/sns/userinfo?access_token=ACCESS_TOKEN&openid=OPENID&lang=zh_CN
```

Response Example

``` json
{   
  "openid": "OPENID",
  "nickname": NICKNAME,
  "sex": 1,
  "province":"PROVINCE",
  "city":"CITY",
  "country":"COUNTRY",
  "headimgurl":"https://thirdwx.qlogo.cn/mmopen/g3MonUZtNHkdmzicIlibx6iaFqAc56vxLSUfpb6n5WKSYVY0ChQKkiaJSgQ1dZuTOgvLLrhJbERQQ4eMsv84eavHiaiceqxibJxCfHe/46",
  "privilege":[ "PRIVILEGE1" "PRIVILEGE2"     ],
  "unionid": "o6_bmasdasdsad6_2sgVt7hMZOPfL"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40003",
    "Error Description": "invalid openid",
    "Solution": "Invalid OpenID. Developers should verify whether the user (associated with this OpenID) has followed the Official Account, or if this OpenID belongs to another Official Account."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Service Account": "Certified Only",
    "Mobile App": "✔",
    "Website App": "✔"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
