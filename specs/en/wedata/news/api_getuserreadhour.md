# Retrieve Hourly Reading Data for Articles

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getuserreadhour

This API is used to retrieve hourly reading data for articles.

**Note: This API is no longer being maintained. Please replace it with the following new APIs as soon as possible:**

[Retrieve Daily Reading Data for Published Articles](api_getarticleread)

[Retrieve Daily Sharing Data for Published Articles](api_getarticleshare)

[Retrieve Summary Data for Published Articles](api_getbizsummary)

[Retrieve Detailed Publishing Data for Published Articles](api_getarticletotaldetail)

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getuserreadhour?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.datacube.getUserReadHour

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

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
    "Parameter": "begin_date",
    "Type": "string",
    "Required": "Yes",
    "Example": "2023-01-01",
    "Description": "Start date (YYYY-MM-DD)"
  },
  {
    "Parameter": "end_date",
    "Type": "string",
    "Required": "Yes",
    "Example": "2023-01-01",
    "Description": "End date (Maximum value is yesterday)"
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
    "Description": "Date of the data, which must be between begin_date and end_date."
  },
  {
    "Parameter": "ref_hour",
    "Type": "number",
    "Description": "Hour of the data"
  },
  {
    "Parameter": "user_source",
    "Type": "number",
    "Description": "Entry point from which users accessed and read the article. 99999999: All; 0: Chat; 1: Friends; 2: Moments; 4: Message History; 5: Others; 6: Discover; 7: Search;"
  },
  {
    "Parameter": "int_page_read_user",
    "Type": "number",
    "Description": "Number of unique users who viewed the article page (the page accessed by clicking the broadcast article card)."
  },
  {
    "Parameter": "int_page_read_count",
    "Type": "number",
    "Description": "Total views of the article page."
  },
  {
    "Parameter": "ori_page_read_user",
    "Type": "number",
    "Description": "Number of unique users who viewed the original article page (the page accessed by clicking \"Read More\" on the article page). If there is no original article page, this value is 0."
  },
  {
    "Parameter": "ori_page_read_count",
    "Type": "number",
    "Description": "Total views of the original article page."
  },
  {
    "Parameter": "share_user",
    "Type": "number",
    "Description": "Number of users who shared the article."
  },
  {
    "Parameter": "share_count",
    "Type": "number",
    "Description": "Total number of shares."
  },
  {
    "Parameter": "add_to_fav_user",
    "Type": "number",
    "Description": "Number of users who favorited the article."
  },
  {
    "Parameter": "add_to_fav_count",
    "Type": "number",
    "Description": "Total number of favorites."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "begin_date": "2014-12-08",
  "end_date": "2014-12-08"
}
```

Response Example

``` json
{ 
   {
   "list": [
       {
           "ref_date": "2020-02-18", 
           "ref_hour": 0, 
           "user_source": 99999999, 
           "int_page_read_user": 9028, 
           "int_page_read_count": 11815, 
           "ori_page_read_user": 0, 
           "ori_page_read_count": 0, 
           "share_user": 279, 
           "share_count": 340, 
           "add_to_fav_user": 0, 
           "add_to_fav_count": 0
       }, 
       {
           "ref_date": "2020-02-18", 
           "ref_hour": 0, 
           "user_source": 0 
           "int_page_read_user": 6812, 
           "int_page_read_count": 9172, 
           "ori_page_read_user": 0, 
           "ori_page_read_count": 0, 
           "share_user": 164, 
           "share_count": 196, 
           "add_to_fav_user": 0, 
           "add_to_fav_count": 0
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
    "Solution": "System is busy. Please ask the developer to try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret is incorrect when retrieving access_token, or access_token is invalid. Please verify the correctness of the AppSecret, or ensure that you are calling the API for the correct Official Account."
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
