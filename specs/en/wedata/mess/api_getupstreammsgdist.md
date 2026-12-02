# Retrieve Message Sending Distribution Data

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getupstreammsgdist

This API is used to retrieve message sending distribution data.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getupstreammsgdist?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.datacube.getUpstreamMsgDist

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
    "Description": "Start date (Format: yyyy-MM-dd). The range must not exceed 15 days."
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
    "Description": "The date of the data. It must fall between begin_date and end_date."
  },
  {
    "Parameter": "count_interval",
    "Type": "number",
    "Description": "The range of the daily message sending distribution. 0 represents \"0\", 1 represents \"1-5\", 2 represents \"6-10\", and 3 represents \"More than 10\"."
  },
  {
    "Parameter": "msg_user",
    "Type": "number",
    "Description": "The number of users who sent messages (upstream messages) to the Official Account."
  }
]
```

## 4. Notes

1. The database on the API side only stores data from December 1, 2014, onwards. Dates before this cannot be queried. Even if data is found, it is considered unreliable dirty data.
2. Developers are advised to save the retrieved data in their own database after calling the API. This not only speeds up subsequent user access but also reduces unnecessary overhead on WeChat’s API calls.
3. To ensure that Official Account data has completed statistical processing, please query the previous day’s data after 8:00 AM daily.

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
    "Solution": "The system is busy. Developers are advised to retry later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "An incorrect AppSecret was provided when retrieving access_token, or the access_token is invalid. Developers should carefully verify the correctness of the AppSecret or check if the API is being called for the appropriate Official Account."
  },
  {
    "Error Code": "61500",
    "Error Description": "date format error",
    "Solution": "Invalid date format"
  },
  {
    "Error Code": "61501",
    "Error Description": "date range error",
    "Solution": "Time range exceeds the maximum limit"
  },
  {
    "Error Code": "61503",
    "Error Description": "data not ready  please try later",
    "Solution": "Data statistical processing is not complete"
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
