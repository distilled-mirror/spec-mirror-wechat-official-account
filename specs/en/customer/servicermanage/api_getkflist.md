# Get All Customer Service Accounts

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getkflist

This API is used to retrieve all customer service accounts.

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/cgi-bin/customservice/getkflist?access_token=ACCESS_TOKEN&business_id=BUSINESS_ID
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 1, 6, 19, 100-101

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
  },
  {
    "Parameter": "business_id",
    "Type": "string",
    "Required": "No",
    "Description": "The \u0000INLINECODE_1\u0000 of the customer service sub-account. For standard accounts (Official Accounts, Service Accounts), the \u0000INLINECODE_2\u0000 is not required."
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
    "Parameter": "kf_list",
    "Type": "objarray",
    "Description": "Customer service list"
  }
]
```

">

### Res.kf_list(Array) `Object Payload`

Customer service list

```json
[
  {
    "Parameter": "kf_account",
    "Type": "string",
    "Description": "Full customer service account. Format: account_prefix@Official_Account_WeChat_ID"
  },
  {
    "Parameter": "kf_nick",
    "Type": "string",
    "Description": "Customer service nickname"
  },
  {
    "Parameter": "kf_id",
    "Type": "string",
    "Description": "Customer service ID"
  },
  {
    "Parameter": "kf_headimgurl",
    "Type": "string",
    "Description": "Customer service avatar"
  },
  {
    "Parameter": "kf_wx",
    "Type": "string",
    "Description": "If the customer service account is linked to a staff member's WeChat ID, the WeChat ID is displayed here."
  },
  {
    "Parameter": "invite_wx",
    "Type": "string",
    "Description": "If the customer service account is not yet linked to a WeChat ID but a link invitation has been issued, the WeChat ID of the invitation is displayed here."
  },
  {
    "Parameter": "invite_expire_time",
    "Type": "string",
    "Description": "If the customer service account is not yet linked to a WeChat ID but a link invitation has been issued, this field indicates the expiration time of the invitation, as a Unix timestamp."
  },
  {
    "Parameter": "invite_status",
    "Type": "string",
    "Description": "Invitation status: \"waiting\" (pending confirmation), \"rejected\" (declined), or \"expired\"."
  },
  {
    "Parameter": "kf_openid",
    "Type": "string",
    "Description": "Customer service OpenID"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{}
```

Response Example

```json
 {
     "kf_online_list" : [
       {
            "kf_account" : "",
            "kf_headimgurl" : "http://mmbiz.qpic.cn/mmbiz/4whpV1VZl2iccsvYbHvnphkyGtnvjfUS8Ym0GSaLic0FD3vN0V8PILcibEGb2fPfEOmw/0",
            "kf_id" : "1001",
            "kf_nick" : "ntest1",
            "kf_wx" : "kfwx1",
            "kf_openid": "kfopenid1"
         },
         {
             "kf_account" : "test1@test" ,
              "status" : 1,
              "kf_id" : "1001" ,
              "accepted_case" : 1
         },
         {
             "kf_account" :"test2@test" ,
              "status" : 1,
              "kf_id" :"1002" ,
              "accepted_case" : 2
         }
     ]
 }
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "Success"
  },
  {
    "Error Code": "40003",
    "Error Description": "Invalid OpenID"
  },
  {
    "Error Code": "40005",
    "Error Description": "Unsupported media type"
  },
  {
    "Error Code": "40009",
    "Error Description": "Invalid media file length"
  },
  {
    "Error Code": "65400",
    "Error Description": "API unavailable, indicating that the new version of the customer service feature has not been enabled or upgraded."
  },
  {
    "Error Code": "65401",
    "Error Description": "Invalid customer service account"
  },
  {
    "Error Code": "65402",
    "Error Description": "The customer service account is not yet linked to a WeChat ID and cannot be used."
  },
  {
    "Error Code": "65403",
    "Error Description": "Invalid customer service nickname"
  },
  {
    "Error Code": "65404",
    "Error Description": "Invalid customer service account"
  },
  {
    "Error Code": "65405",
    "Error Description": "The account limit has been reached; no more accounts can be added."
  },
  {
    "Error Code": "65406",
    "Error Description": "The customer service account already exists."
  },
  {
    "Error Code": "65407",
    "Error Description": "The invitee is already a customer service agent for this Official Account."
  },
  {
    "Error Code": "65408",
    "Error Description": "An invitation has already been sent to this WeChat ID by this Official Account."
  },
  {
    "Error Code": "65409",
    "Error Description": "Invalid WeChat ID"
  },
  {
    "Error Code": "65410",
    "Error Description": "The invitee has reached the limit for linking customer service accounts to this Official Account."
  },
  {
    "Error Code": "65411",
    "Error Description": "There is already a pending invitation for this account; duplicate invitations are not allowed."
  },
  {
    "Error Code": "65412",
    "Error Description": "This account is already linked to a WeChat ID; no invitation can be sent."
  },
  {
    "Error Code": "65413",
    "Error Description": "No session information exists for the corresponding user."
  },
  {
    "Error Code": "65414",
    "Error Description": "The customer is currently being served by another customer service agent."
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "✔",
    "Official Account": "Certified Only",
    "Service Account": "Certified Only",
    "Mini Game": "✔"
  }
]
```

- ✔：This account type can call this API。
- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
