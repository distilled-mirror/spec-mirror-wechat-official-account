# Retrieve Message Sending Overview Data

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getupstreammsg

This API is used to retrieve message sending overview data.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getupstreammsg?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.datacube.getUpstreamMsg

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
    "Description": "Start date (format: yyyy-MM-dd). The difference between this date and end_date must be less than 7 days."
  },
  {
    "Parameter": "end_date",
    "Type": "string",
    "Required": "Yes",
    "Example": "2014-12-08",
    "Description": "End date (maximum value is yesterday)"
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
    "Description": "The date of the data, which must be between begin_date and end_date."
  },
  {
    "Parameter": "msg_type",
    "Type": "number",
    "Description": "Message type, with the following meanings: 1 for text, 2 for image, 3 for voice, 4 for video, and 6 for third-party app messages (link messages)."
  },
  {
    "Parameter": "msg_user",
    "Type": "number",
    "Description": "The number of users who sent messages to the Official Account."
  },
  {
    "Parameter": "msg_count",
    "Type": "number",
    "Description": "The total number of messages sent to the Official Account."
  }
]
```

## 4. Notes

1. Data on the API side has been stored since 2014-12-01.
2. Developers are advised to cache data to improve performance.
3. Please query yesterday's data after 8:00 daily.

## 5. Code Example

Request Example

``` json
{
  "begin_date": "2014-12-07",
  "end_date": "2014-12-08"
}
```

Response Example

``` json
{
  "list": [
    {
      "ref_date": "2014-12-07",
      "msg_type": 1,
      "msg_user": 282,
      "msg_count": 817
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
    "Solution": "The system is busy. Please try again later, developer."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Error in AppSecret or invalid access_token when obtaining access_token. Developers should carefully verify the correctness of the AppSecret or check if the API is being called for the correct Official Account."
  },
  {
    "Error Code": "61500",
    "Error Description": "date format error",
    "Solution": "Invalid date format"
  },
  {
    "Error Code": "61501",
    "Error Description": "date range error",
    "Solution": "Time span exceeds the maximum limit"
  },
  {
    "Error Code": "61503",
    "Error Description": "data not ready  please try later",
    "Solution": "Data statistics processing not completed"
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
