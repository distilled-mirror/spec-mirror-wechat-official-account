# Retrieve Passive Reply Distribution Data

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getinterfacesummaryhour

This API is used to retrieve passive reply distribution data.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getinterfacesummaryhour?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.datacube.getInterfaceSummaryHour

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

None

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
    "Description": "Date of the data"
  },
  {
    "Parameter": "ref_hour",
    "Type": "number",
    "Description": "Hour of the data"
  },
  {
    "Parameter": "callback_count",
    "Type": "number",
    "Description": "Number of times user messages were passively replied after receiving messages via the server configuration URL"
  },
  {
    "Parameter": "fail_count",
    "Type": "number",
    "Description": "Number of failures for the above actions"
  },
  {
    "Parameter": "total_time_cost",
    "Type": "number",
    "Description": "Total duration. Dividing this by \u0000INLINECODE_4\u0000 yields the average duration."
  },
  {
    "Parameter": "max_time_cost",
    "Type": "number",
    "Description": "Maximum duration"
  }
]
```

## 4. Notes

1. Only data from December 1, 2014, onwards is supported for queries.
2. It is recommended to query the previous day's data after 8:00 AM daily.
3. The maximum time span is 1 day.

## 5. Code Example

Request Example

``` json
{
  "begin_date": "2014-12-01",
  "end_date": "2014-12-01"
}
```

Response Example

``` json
{
  "list": [
    {
      "ref_date": "2014-12-01",
      "ref_hour": 0,
      "callback_count": 331,
      "fail_count": 18,
      "total_time_cost": 167870,
      "max_time_cost": 5042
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
    "Solution": "System is busy. Please wait and try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Incorrect AppSecret when obtaining \u0000INLINECODE_5\u0000, or invalid \u0000INLINECODE_6\u0000. Please verify the correctness of the AppSecret, or check if the API is being called for the appropriate Official Account."
  },
  {
    "Error Code": "61500",
    "Error Description": "date format error",
    "Solution": "Invalid date format"
  },
  {
    "Error Code": "61501",
    "Error Description": "date range error",
    "Solution": "The difference between \u0000INLINECODE_7\u0000 and \u0000INLINECODE_8\u0000 exceeds the maximum span"
  },
  {
    "Error Code": "61503",
    "Error Description": "data not ready  please try later",
    "Solution": "Data has not been generated yet"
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
