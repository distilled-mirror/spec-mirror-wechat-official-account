# Create Tag

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: createTag

This API is used to create tags for an Official Account.

Developers can use the related APIs for user tag management to perform operations such as creating, querying, modifying, and deleting Official Account tags. They can also tag users or remove tags from users.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/tags/create?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.tags.create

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
    "Parameter": "tag",
    "Type": "object",
    "Required": "Yes",
    "Description": "Tag information"
  }
]
```

### Body.tag `Object Payload`

Tag information

```json
[
  {
    "Parameter": "name",
    "Type": "string",
    "Required": "Yes",
    "Description": "Tag name (within 30 characters)"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "tag",
    "Type": "object",
    "Description": "Tag information"
  }
]
```

### Res.tag `Object Payload`

Tag information

```json
[
  {
    "Parameter": "id",
    "Type": "number",
    "Description": "Tag ID"
  },
  {
    "Parameter": "name",
    "Type": "string",
    "Description": "Tag name"
  }
]
```

## 4. Notes

An Official Account can create a maximum of 100 tags.

## 5. Code Example

Request Example

``` json
{
  "tag": {
    "name": "Guangdong"
  }
}
```

Response Example

``` json
{
  "tag": {
    "id": 134,
    "name": "Guangdong"
  }
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System is busy. Developers should wait a moment and try again."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or not the most recently obtained access_token. Developers should verify the validity of the access_token."
  },
  {
    "Error Code": "41001",
    "Error Description": "access_token missing",
    "Solution": "Missing access_token parameter"
  },
  {
    "Error Code": "42001",
    "Error Description": "access_token expired",
    "Solution": "access_token has expired. Please check the validity period of the access_token. For detailed mechanism explanations regarding the access_token, refer to \"Basic Support - Get access_token\"."
  },
  {
    "Error Code": "44002",
    "Error Description": "empty post data",
    "Solution": "The passed parameters are empty"
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "Exceeded the daily API call limit"
  },
  {
    "Error Code": "45056",
    "Error Description": "Exceeded the maximum number of tags",
    "Solution": "Reduce the number of tags appropriately"
  },
  {
    "Error Code": "45157",
    "Error Description": "Invalid tag name",
    "Solution": "Check the tag name"
  },
  {
    "Error Code": "45158",
    "Error Description": "Tag name exceeds length limit",
    "Solution": "Check the tag name"
  },
  {
    "Error Code": "47001",
    "Error Description": "post data format error",
    "Solution": "Incorrect parameter format"
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "The API feature is not authorized. Please confirm that the Official Account/Service Account has been granted access to this API. You can check API permissions in the \"Official Platform Website - Developer Center page\"."
  },
  {
    "Error Code": "50002",
    "Error Description": "user limited",
    "Solution": "User is restricted. This may be because the user account has been frozen or deleted."
  },
  {
    "Error Code": "61007",
    "Error Description": "api is unauthorized to component",
    "Solution": "The corresponding permission set has not yet been authorized to the third-party platform."
  },
  {
    "Error Code": "61016",
    "Error Description": "function category of API need be confirmed by component",
    "Solution": ""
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
