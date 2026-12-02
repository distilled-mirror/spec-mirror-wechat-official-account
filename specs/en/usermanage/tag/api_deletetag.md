# Delete Tag

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: deleteTag

This API is used to delete existing tag information.

Developers can use the user tag management APIs to create, query, update, or delete tags for Official Accounts, and to apply or remove tags for users.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/tags/delete?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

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
    "Parameter": "tag",
    "Type": "object",
    "Required": "No",
    "Description": "Tag Information"
  }
]
```

### Body.tag `Object Payload`

Tag Information

```json
[
  {
    "Parameter": "id",
    "Type": "number",
    "Required": "No",
    "Description": "Tag ID"
  }
]
```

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
    "Description": "Error Description"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "tag":{
    "id" : 134
  }
}
```

Response Example

``` json
{
  "errcode":0,
  "errmsg":"ok"
} 
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or not the most recently obtained access_token. Developers should verify the validity of the access_token."
  },
  {
    "Error Code": "41001",
    "Error Description": "access_token missing",
    "Solution": "The access_token parameter is missing."
  },
  {
    "Error Code": "42001",
    "Error Description": "access_token expired",
    "Solution": "The access_token has expired. Please check the validity period of the access_token. For details on the access_token mechanism, refer to \"Basic Support - Obtaining access_token\"."
  },
  {
    "Error Code": "44002",
    "Error Description": "empty post data",
    "Solution": "The passed parameter is empty."
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "The daily call limit for this API has been exceeded."
  },
  {
    "Error Code": "45058",
    "Error Description": "can't modify sys tag",
    "Solution": "Modifying system tags is prohibited."
  },
  {
    "Error Code": "47001",
    "Error Description": "post data format error",
    "Solution": "Incorrect parameter format."
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "The API feature is not authorized. Please confirm that the Official Account/Service Account has access to this API. You can check API permissions in \"Official Platform Website - Developer Center\"."
  },
  {
    "Error Code": "61004",
    "Error Description": "access clientip is not registered",
    "Solution": "The exit IP for the third-party platform has not been configured."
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
