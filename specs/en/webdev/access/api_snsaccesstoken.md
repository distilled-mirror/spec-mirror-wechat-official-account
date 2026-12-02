# Retrieve User Authorization Credentials

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: snsAccessToken

Exchange code for Web Authorization User access_token

This API is different from [Getting Interface Call Credentials](/doc/service/api/base/api_getaccesstoken.en.md). It is for obtaining user-level authorization tokens. This token can only be used to retrieve information related to the authorized user and cannot be used to call other APIs.

Note: The rate limit for this API is 50,000 requests/minute.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/sns/oauth2/access_token?appid=wx520c15f417810387&secret=SECRET&code=CODE&grant_type=authorization_code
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
    "Example": "wx520c15f417810387",
    "Description": "The unique identifier of the Official Account"
  },
  {
    "Parameter": "secret",
    "Type": "string",
    "Required": "Yes",
    "Example": "-",
    "Description": "The appsecret of the Official Account"
  },
  {
    "Parameter": "code",
    "Type": "string",
    "Required": "Yes",
    "Example": "-",
    "Description": "Enter the code parameter obtained in Step 1"
  },
  {
    "Parameter": "grant_type",
    "Type": "string",
    "Required": "Yes",
    "Example": "authorization_code",
    "Description": "Set to authorization_code"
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
    "Parameter": "access_token",
    "Type": "string",
    "Description": "Web Authorization interface call credential. Note: This access_token is different from the regular access_token in Basic Support."
  },
  {
    "Parameter": "expires_in",
    "Type": "number",
    "Description": "Timeout period for the access_token interface call credential, in seconds"
  },
  {
    "Parameter": "refresh_token",
    "Type": "string",
    "Description": "User refreshes access_token"
  },
  {
    "Parameter": "openid",
    "Type": "string",
    "Description": "Unique user identifier. Note: Even if a user has not followed the Official Account, visiting the Official Account's webpage will generate a unique OpenID for the user-Official Account pair."
  },
  {
    "Parameter": "unionid",
    "Type": "string",
    "Description": "Unified user identifier (for applications under a single WeChat Open Platform account, the unionid for the same user is unique). Returned only when the scope is \"snsapi_userinfo\""
  },
  {
    "Parameter": "is_snapshotuser",
    "Type": "number",
    "Description": "Whether it is a snapshot mode virtual account. Returned only if the user is a snapshot mode virtual account; the value is 1."
  }
]
```

## 4. Notes

#### Differences Between Web Authorization access_token and Regular access_token

1. WeChat Web Authorization is implemented through the `OAuth2.0` mechanism. After a user authorizes the Official Account, the Official Account obtains a Web-specific interface call credential (Web Authorization access_token). Using this Web Authorization access_token, you can call post-authorization APIs, such as retrieving basic user information.
2. For other WeChat APIs, you must use the regular access_token obtained via the [Getting Interface Call Credentials]() API in Basic Support.

#### Explanation of the Two Web Authorization Scopes

1. Web authorization initiated with `snsapi_base` as the `scope` is used to obtain the `openid` of the user entering the page. It is a **silent authorization** that automatically redirects to the callback page. From the user's perspective, they directly enter the callback page (often a business page).
2. Web authorization initiated with `snsapi_userinfo` as the `scope` is used to obtain basic user information. However, this type of authorization requires the user's manual consent. Once the user has consented, you can retrieve the user's basic information after authorization without requiring the user to follow the Official Account.
3. The "Get Basic User Information" API in the User Management category can only be used to retrieve basic user information based on the user's OpenID after the user has interacted with the Official Account via messages or triggered a follow event. This API, like other WeChat APIs, can only be called successfully if the user (identified by openid) has followed the Official Account.

#### UnionID Mechanism

1. Note that retrieving basic user information via Web Authorization also follows the `UnionID` mechanism. If developers have multiple Official Accounts or need to unify user accounts between Official Accounts and mobile applications, they must bind the Official Accounts on the WeChat Open Platform (open.weixin.qq.com) to utilize the `UnionID` mechanism to meet these requirements.
2. Explanation of the UnionID mechanism: If a developer owns multiple mobile applications, website applications, and Official Accounts, they can use the unionid retrieved from basic user information to distinguish user uniqueness. For the same user, the unionid is identical across different applications (mobile apps, website apps, and Official Accounts) under the same WeChat Open Platform account.

## 5. Code Example

Request Example

``` bash
https://api.weixin.qq.com/sns/oauth2/access_token?appid=APPID&secret=SECRET&code=CODE&grant_type=authorization_cod
```

Response Example

``` json
{
  "access_token": "ACCESS_TOKEN",
  "expires_in": 7200,
  "refresh_token": "REFRESH_TOKEN",
  "openid": "OPENID",
  "unionid": "UNIONID",
  "is_snapshotuser": 1
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40029",
    "Error Description": "invalid code",
    "Solution": "Invalid code parameter"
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
