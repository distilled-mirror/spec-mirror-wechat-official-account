# Query Mass Message Sending Status

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: massmsgget

This API is used to query the sending status of mass messages.

#### API Mass Message Security Protection

For users with API mass message protection enabled, after mass sending to all users, you must wait for administrator confirmation. If the administrator rejects the request or does not confirm within 30 minutes, the mass message fails. Users can disable the API mass message protection feature via "Settings > Security Center > Risky Operation Protection".

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/message/mass/get?access_token=ACCESS_TOKEN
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

```json
[
  {
    "Parameter": "msg_id",
    "Type": "string",
    "Required": "Yes",
    "Description": "The message ID returned after mass sending"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "msg_id",
    "Type": "string",
    "Description": "The message ID returned after mass sending"
  },
  {
    "Parameter": "msg_status",
    "Type": "string",
    "Description": "The status after sending the message. SEND_SUCCESS indicates successful sending, SENDING indicates sending in progress, SEND_FAIL indicates sending failure, and DELETE indicates deleted."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
   "msg_id": "201053012"
}
```

Response Example

``` json
{
     "msg_id":201053012,
     "msg_status":"SEND_SUCCESS"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "access_token is invalid or not the latest. Please verify the validity of the access_token."
  },
  {
    "Error Code": "40059",
    "Error Description": "invalid msg id",
    "Solution": "Parameter msg_id is incorrect"
  },
  {
    "Error Code": "41001",
    "Error Description": "access_token missing",
    "Solution": "Missing access_token parameter"
  },
  {
    "Error Code": "42001",
    "Error Description": "access_token expired",
    "Solution": "access_token has expired. Please check the expiration of the access_token. Refer to Basic Support - Obtaining access_token for detailed mechanism instructions on access_token."
  },
  {
    "Error Code": "43002",
    "Error Description": "require POST method",
    "Solution": "Incorrect method invocation. Please use the POST method."
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "Exceeds daily API call limit"
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "API feature is not authorized. Please ensure the Official Account/Service Account has permission for this API. You can check API permissions on the \"WeChat Official Platform Website - Developer Center\"."
  },
  {
    "Error Code": "48004",
    "Error Description": "api forbidden for irregularities view detail on mp.weixin.qq.com",
    "Solution": "API is blocked. Please log in to mp.weixin.qq.com for details."
  },
  {
    "Error Code": "89504",
    "Error Description": "Mass message is still in the approval process",
    "Solution": "Please wait or contact the administrator for confirmation"
  },
  {
    "Error Code": "89505",
    "Error Description": "Mass message enters administrator confirmation process",
    "Solution": "Please wait or contact the administrator for confirmation"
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
