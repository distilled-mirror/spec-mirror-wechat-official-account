# Retrieve User Increase and Decrease Data

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getusersummary

This API is used to retrieve user increase and decrease data for analytics.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getusersummary?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.datacube.getUserSummary

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 2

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
    "Example": "2014-12-02",
    "Description": "Start date (format: yyyy-MM-dd)."
  },
  {
    "Parameter": "end_date",
    "Type": "string",
    "Required": "Yes",
    "Example": "2014-12-07",
    "Description": "End date (maximum span: 7 days)."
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
    "Description": "Data list."
  }
]
```

">

### Res.list(Array) `Object Payload`

Data list.

```json
[
  {
    "Parameter": "ref_date",
    "Type": "string",
    "Description": "Date of the data."
  },
  {
    "Parameter": "user_source",
    "Type": "number",
    "Description": "User channel. The meanings of the numeric values are as follows: 0 for Others Total, 1 for Official Account Search, 17 for Business Card Sharing, 30 for QR Code Scanning, 57 for Account Name in Articles, 100 for WeChat Ads, 161 for Share by Others, 149 for Mini Program Follow, 200 for Video Account, 201 for Live Streaming."
  },
  {
    "Parameter": "new_user",
    "Type": "number",
    "Description": "Number of new users."
  },
  {
    "Parameter": "cancel_user",
    "Type": "number",
    "Description": "Number of users who unfollowed. The net increase in users is calculated as new_user minus cancel_user."
  }
]
```

## 4. Notes

1. API-side data storage begins from 2014-12-01.
2. Developers are advised to save the data independently.
3. Retrieve data for the previous day after 8:00 AM daily.
4. The "Share by Others" channel was added starting from April 2020.
5. Channels such as "WeChat Ads" were added starting from June 2020.
6. Follows after payment are included in the "Others" total starting from June 2023.

## 5. Code Example

Request Example

``` json
{
  "begin_date": "2014-12-02",
  "end_date": "2014-12-07"
}
```

Response Example

``` json
{
  "list": [
    {
      "ref_date": "2014-12-07",
      "user_source": 0,
      "new_user": 0,
      "cancel_user": 0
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
    "Solution": "System is busy. Please try again later, developer."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret error when retrieving access_token, or access_token is invalid. Please verify the correctness of the AppSecret, or check if you are calling the API for the appropriate Official Account."
  },
  {
    "Error Code": "61500",
    "Error Description": "date format error",
    "Solution": "Date format error."
  },
  {
    "Error Code": "61501",
    "Error Description": "date range error",
    "Solution": "Date span exceeds the limit."
  },
  {
    "Error Code": "61503",
    "Error Description": "data not ready  please try later",
    "Solution": "Data for the specified date has not been generated yet."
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
