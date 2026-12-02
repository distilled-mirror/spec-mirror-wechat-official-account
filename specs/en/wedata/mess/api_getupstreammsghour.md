# Retrieve Message Sending Time-Slot Data

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getupstreammsghour

This API is used to retrieve time-slot statistical data for message sending.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getupstreammsghour?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.datacube.getUpstreamMsgHour

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 1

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
    "Parameter": "begin_date",
    "Type": "string",
    "Required": "Yes",
    "Example": "2014-12-07",
    "Description": "Start date (Format: yyyy-MM-dd)"
  },
  {
    "Parameter": "end_date",
    "Type": "string",
    "Required": "Yes",
    "Example": "2014-12-07",
    "Description": "End date (Must be the same day)"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "list",
    "Type": "objarray",
    "Description": "Data list"
  }
]
```

">

### Res.list(Array) `Object Payload`

Data list

```json
[
  {
    "Parameter": "ref_date",
    "Type": "string",
    "Description": "The date of the data, which must be between \u0000INLINECODE_4\u0000 and \u0000INLINECODE_5\u0000."
  },
  {
    "Parameter": "msg_type",
    "Type": "number",
    "Description": "Message type, defined as follows: 1 for text, 2 for image, 3 for voice, 4 for video, and 6 for third-party application messages (link messages)."
  },
  {
    "Parameter": "msg_user",
    "Type": "number",
    "Description": "The number of users who sent messages (upstream) to the Official Account."
  },
  {
    "Parameter": "msg_count",
    "Type": "number",
    "Description": "The total number of messages sent (upstream)."
  }
]
```

## 4. Notes

1. API-side data storage begins from 2014-12-01.
2. We recommend that developers cache the data to improve performance.
3. Please query yesterday's data after 8:00 AM daily.

## 5. Code Example

Request Example

``` json
{
  "begin_date": "2014-12-07",
  "end_date": "2014-12-07"
}
```

Response Example

``` json
{
  "list": [
    {
      "ref_date": "2014-12-07",
      "ref_hour": 0,
      "msg_type": 1,
      "msg_user": 9,
      "msg_count": 10
    }
  ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "The system is busy. Developers should try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect when retrieving the \u0000INLINECODE_6\u0000, or the \u0000INLINECODE_7\u0000 is invalid. Please verify the correctness of the AppSecret or ensure that the API is being called for the appropriate Official Account."
  },
  {
    "Error Code": "61500",
    "Error Description": "date format error",
    "Solution": "Incorrect date format"
  },
  {
    "Error Code": "61501",
    "Error Description": "date range error",
    "Solution": "Time range exceeds the maximum limit"
  },
  {
    "Error Code": "61503",
    "Error Description": "data not ready  please try later",
    "Solution": "Data statistics processing is incomplete"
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
