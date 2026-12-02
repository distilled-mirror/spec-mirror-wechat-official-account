# Get Daily Data of Mass-Sent Articles

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getarticlesummary

This API is used to retrieve the daily reading data for all mass-sent articles that were read on a specific day.

**Note: This API is no longer maintained. Please replace it with the new APIs below as soon as possible**:

[Get Daily Reading Data of Published Content](api_getarticleread)

[Get Daily Sharing Data of Published Content](api_getarticleshare)

[Get Summary Data of Published Content](api_getbizsummary)

[Get Detailed Data of Published Content](api_getarticletotaldetail)

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getarticlesummary?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.datacube.getArticleSummary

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
    "Description": "Data for all articles that were read within this date range (Mass-sent articles only)"
  }
]
```

">

### Res.list(Array) `Object Payload`

Data for all articles that were read within this date range (Mass-sent articles only)

```json
[
  {
    "Parameter": "ref_date",
    "Type": "string",
    "Description": "The date of the data, which must be between begin_date and end_date"
  },
  {
    "Parameter": "msgid",
    "Type": "string",
    "Description": "Note: The msgid here is actually composed of msgid (the ID of the image-text message, which is also the msg_data_id returned after calling the mass-send API) and index (the message order index). For example, 12003_3, where 12003 is the msgid, i.e., the ID of a specific mass-sent message; and 3 is the index. Assuming this mass-sent message contained 5 articles (as it may include multiple image-text items), 3 indicates the 3rd article out of the 5."
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Description": "Title of the image-text message"
  },
  {
    "Parameter": "int_page_read_user",
    "Type": "number",
    "Description": "Number of users who read the image-text page (the page entered by clicking the mass-sent article card)"
  },
  {
    "Parameter": "int_page_read_count",
    "Type": "number",
    "Description": "Number of reads of the image-text page"
  },
  {
    "Parameter": "ori_page_read_user",
    "Type": "number",
    "Description": "Number of users who read the original text page (the page entered by clicking \"Read Original\" on the image-text page). This value is 0 if there is no original text page."
  },
  {
    "Parameter": "ori_page_read_count",
    "Type": "number",
    "Description": "Number of reads of the original text page"
  },
  {
    "Parameter": "share_user",
    "Type": "number",
    "Description": "Number of users who shared"
  },
  {
    "Parameter": "share_count",
    "Type": "number",
    "Description": "Number of shares"
  },
  {
    "Parameter": "add_to_fav_user",
    "Type": "number",
    "Description": "Number of users who added to favorites"
  },
  {
    "Parameter": "add_to_fav_count",
    "Type": "number",
    "Description": "Number of times added to favorites"
  }
]
```

## 4. Notes

1. Data storage started on December 1, 2014. Data for dates prior to this is invalid.
2. Developers are advised to cache the data locally.
3. Only articles with a total number of views greater than or equal to 3 are included in the statistics.
4. It is recommended to query the previous day's data after 8:00 AM.
5. A new field for propagation channels was added starting February 28, 2020.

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
  "list": [
    {
      "ref_date": "2014-12-08",
      "msgid": "10000050_1",
      "title": "December 27th DiLi Daily",
      "int_page_read_user": 23676,
      "int_page_read_count": 25615,
      "ori_page_read_count": 34,
      "share_user": 122,
      "share_count": 994,
      "add_to_fav_user": 1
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
    "Solution": "System is busy. Please wait a moment and try again."
  },
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret is incorrect when getting access_token, or access_token is invalid. Developers should carefully verify the correctness of the AppSecret or check if the API is being called for the correct Official Account."
  },
  {
    "Error Code": "61500",
    "Error Description": "date range error",
    "Solution": "Date range exceeds API limits"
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
