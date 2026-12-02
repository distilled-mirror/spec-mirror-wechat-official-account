# Retrieve Monthly Message Sending Distribution Data

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getupstreammsgdistmonth

This API is used to retrieve monthly message sending distribution data.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getupstreammsgdistmonth?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.datacube.getUpstreamMsgDistMonth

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
    "Description": "Start date (format: yyyy-MM-dd). The time span must not exceed 15 days."
  },
  {
    "Parameter": "end_date",
    "Type": "string",
    "Required": "Yes",
    "Example": "2014-12-08",
    "Description": "End date"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "list",
    "Type": "object",
    "Description": "Data list"
  }
]
```

### Res.list `Object Payload`

Data list

```json
[
  {
    "Parameter": "ref_date",
    "Type": "string",
    "Description": "Date of the data. Must be between \u0000INLINECODE_4\u0000 and \u0000INLINECODE_5\u0000."
  },
  {
    "Parameter": "count_interval",
    "Type": "number",
    "Description": "Interval for daily message sending volume distribution. 0 represents \"0\", 1 represents \"1-5\", 2 represents \"6-10\", and 3 represents \"More than 10\"."
  },
  {
    "Parameter": "msg_user",
    "Type": "number",
    "Description": "Number of users who sent messages upstream (to the Official Account)."
  }
]
```

## 4. Notes

No special notes for this API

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
      "count_interval": 1,
      "msg_user": 246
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
    "Solution": "System is busy. Please try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Invalid AppSecret when retrieving \u0000INLINECODE_6\u0000, or the \u0000INLINECODE_7\u0000 is invalid. Please verify the correctness of the AppSecret, or ensure that the API is being called for the correct Official Account."
  },
  {
    "Error Code": "61500",
    "Error Description": "date format error",
    "Solution": "Invalid date format"
  },
  {
    "Error Code": "61501",
    "Error Description": "date range error",
    "Solution": "Time span exceeds maximum limit"
  },
  {
    "Error Code": "61503",
    "Error Description": "data not ready  please try later",
    "Solution": "Data statistics processing is not complete"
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
