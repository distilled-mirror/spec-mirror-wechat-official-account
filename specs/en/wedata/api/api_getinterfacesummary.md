# Retrieve Passive Response Summary Data

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getinterfacesummary

This API is used to retrieve passive response summary data.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getinterfacesummary?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.datacube.getInterfaceSummary

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 3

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
    "Description": "Start date (in YYYY-MM-DD format)"
  },
  {
    "Parameter": "end_date",
    "Type": "string",
    "Required": "Yes",
    "Example": "2014-12-07",
    "Description": "End date (maximum time span of 30 days)"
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
    "Description": "The date of the data"
  },
  {
    "Parameter": "callback_count",
    "Type": "number",
    "Description": "The number of times user messages were passively responded to after receiving messages via the server configuration address."
  },
  {
    "Parameter": "fail_count",
    "Type": "number",
    "Description": "The number of failures for the above action."
  },
  {
    "Parameter": "total_time_cost",
    "Type": "number",
    "Description": "Total duration. Divide by callback_count to calculate the average duration."
  },
  {
    "Parameter": "max_time_cost",
    "Type": "number",
    "Description": "Maximum duration"
  }
]
```

## 4. Notes

1. Only data from December 1, 2014, onwards is supported.
2. It is recommended to query the previous day's data after 8:00 AM daily.
3. Developers should cache the data themselves to reduce API load.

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
      "callback_count": 36974,
      "fail_count": 67,
      "total_time_cost": 14994291,
      "max_time_cost": 5044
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
    "Solution": "The system is busy. Please try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret error when retrieving access_token, or invalid access_token. Please verify the correctness of the AppSecret, or check if you are calling the API for the correct Official Account."
  },
  {
    "Error Code": "61500",
    "Error Description": "date format error",
    "Solution": "Invalid date format."
  },
  {
    "Error Code": "61501",
    "Error Description": "date range error",
    "Solution": "The difference between begin_date and end_date exceeds the maximum span."
  },
  {
    "Error Code": "61503",
    "Error Description": "data not ready  please try later",
    "Solution": "Data has not been generated yet."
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
