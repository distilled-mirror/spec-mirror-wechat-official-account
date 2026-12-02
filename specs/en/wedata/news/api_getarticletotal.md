# Retrieve total mass send statistics

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getarticletotal

Retrieve the cumulative statistics of mass-sent articles from the date of mass send onwards.

**Note: This API is no longer maintained. Please replace it with the following new APIs as soon as possible**:

[Retrieve daily read data for published content](api_getarticleread)

[Retrieve daily share data for published content](api_getarticleshare)

[Retrieve overall summary data for published content](api_getbizsummary)

[Retrieve detailed publishing data for published content](api_getarticletotaldetail)

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getarticletotal?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.datacube.getArticleTotal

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
    "Example": "ACCESS_TOKEN",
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
    "Parameter": "stat_date",
    "Type": "string",
    "Description": "Statistics date. In the getarticletotal API, ref_date refers to the date the article was mass-sent, while stat_date is the data statistics date."
  },
  {
    "Parameter": "target_user",
    "Type": "number",
    "Description": "Number of users who received the message. This is generally approximately equal to the total number of followers (excluding those in the blacklist or other exceptions where they cannot receive messages)."
  },
  {
    "Parameter": "int_page_read_user",
    "Type": "number",
    "Description": "Number of users who read the article page (the page accessed by clicking the mass-sent article card)"
  },
  {
    "Parameter": "int_page_read_count",
    "Type": "number",
    "Description": "Number of times the article page was read"
  },
  {
    "Parameter": "ori_page_read_user",
    "Type": "number",
    "Description": "Number of users who read the original text page (the page accessed by clicking \"Read Original\" on the article page). This value is 0 if there is no original text page."
  },
  {
    "Parameter": "ori_page_read_count",
    "Type": "number",
    "Description": "Number of times the original text page was read"
  },
  {
    "Parameter": "share_user",
    "Type": "number",
    "Description": "Number of users who shared the article"
  },
  {
    "Parameter": "share_count",
    "Type": "number",
    "Description": "Number of shares"
  },
  {
    "Parameter": "add_to_fav_user",
    "Type": "number",
    "Description": "Number of users who favorited the article"
  },
  {
    "Parameter": "add_to_fav_count",
    "Type": "number",
    "Description": "Number of times the article was favorited"
  },
  {
    "Parameter": "int_page_from_session_read_user",
    "Type": "number",
    "Description": "Number of users who read the article via the Official Account chat session"
  },
  {
    "Parameter": "int_page_from_session_read_count",
    "Type": "number",
    "Description": "Number of times the article was read via the Official Account chat session"
  },
  {
    "Parameter": "int_page_from_hist_msg_read_user",
    "Type": "number",
    "Description": "Number of users who read the article via the Historical Messages page"
  },
  {
    "Parameter": "int_page_from_hist_msg_read_count",
    "Type": "number",
    "Description": "Number of times the article was read via the Historical Messages page"
  },
  {
    "Parameter": "int_page_from_feed_read_user",
    "Type": "number",
    "Description": "Number of users who read the article via Moments"
  },
  {
    "Parameter": "int_page_from_feed_read_count",
    "Type": "number",
    "Description": "Number of times the article was read via Moments;"
  },
  {
    "Parameter": "int_page_from_friends_read_user",
    "Type": "number",
    "Description": "Number of users who read the article via friends' forward"
  },
  {
    "Parameter": "int_page_from_friends_read_count",
    "Type": "number",
    "Description": "Number of times the article was read via friends' forward"
  },
  {
    "Parameter": "int_page_from_other_read_user",
    "Type": "number",
    "Description": "Number of users who read the article from other scenarios"
  },
  {
    "Parameter": "int_page_from_other_read_count",
    "Type": "number",
    "Description": "Number of times the article was read from other scenarios"
  },
  {
    "Parameter": "feed_share_from_session_user",
    "Type": "number",
    "Description": "Number of users who shared the article to Moments via the Official Account chat session"
  },
  {
    "Parameter": "feed_share_from_session_cnt",
    "Type": "number",
    "Description": "Number of times the article was shared to Moments via the Official Account chat session"
  },
  {
    "Parameter": "feed_share_from_feed_user",
    "Type": "number",
    "Description": "Number of users who shared the article to Moments via Moments"
  },
  {
    "Parameter": "feed_share_from_feed_cnt",
    "Type": "number",
    "Description": "Number of times the article was shared to Moments via Moments"
  },
  {
    "Parameter": "feed_share_from_other_user",
    "Type": "number",
    "Description": "Number of users who shared the article to Moments from other scenarios"
  },
  {
    "Parameter": "feed_share_from_other_cnt",
    "Type": "number",
    "Description": "Number of times the article was shared to Moments from other scenarios"
  },
  {
    "Parameter": "int_page_from_kanyikan_read_user",
    "Type": "number",
    "Description": "Number of users who read the article via the \"Take a Look\" source"
  },
  {
    "Parameter": "int_page_from_kanyikan_read_count",
    "Type": "number",
    "Description": "Number of times the article was read via the \"Take a Look\" source"
  },
  {
    "Parameter": "int_page_from_souyisou_read_user",
    "Type": "number",
    "Description": "Number of users who read the article via the \"Search\" source"
  },
  {
    "Parameter": "int_page_from_souyisou_read_count",
    "Type": "number",
    "Description": "Number of times the article was read via the \"Search\" source"
  }
]
```

## 4. Notes

In the details array, the value for each day represents the cumulative total for the article up to that date (not the volume for that specific day).

Please note the distinction between retrieving daily mass send data (getarticlesummary) and total mass send data (getarticletotal) as follows:

1. The former retrieves data such as the number of reads on a specific day for all articles read on that day (limited to mass-sent articles).
2. The latter retrieves data for articles mass-sent on a specific day, from the date of mass send up to the date of the API call (with a maximum of 7 days of data counted after publication). It provides the cumulative total up to each day. For example, if an article published on December 1st received 10,000 reads on Day 1, 20,000 reads on Day 2, and 30,000 reads on Day 3, the getarticletotal API would return: a cumulative read count of 10,000 up to 24:00 on December 1st, 20,000 up to 24:00 on December 2nd, and 30,000 up to 24:00 on December 3rd.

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
           "ref_date": "2014-12-14", 
           "msgid": "202457380_1", 
           "title": "Record of MH370 Losing a Painting", 
           "details": [ 
               { 
                   "stat_date": "2014-12-14", 
                   "target_user": 261917, 
                   "int_page_read_user": 23676, 
                   "int_page_read_count": 25615, 
                   "ori_page_read_user": 29, 
                   "ori_page_read_count": 34, 
                   "share_user": 122, 
                   "share_count": 994, 
                   "add_to_fav_user": 1, 
                   "add_to_fav_count": 3,
                    "int_page_from_session_read_user": 657283, 
                    "int_page_from_session_read_count": 753486, 
                    "int_page_from_hist_msg_read_user": 1669, 
                    "int_page_from_hist_msg_read_count": 1920, 
                    "int_page_from_feed_read_user": 367308, 
                    "int_page_from_feed_read_count": 433422, 
                    "int_page_from_friends_read_user": 15428, 
                    "int_page_from_friends_read_count": 19645, 
                    "int_page_from_other_read_user": 477, 
                    "int_page_from_other_read_count": 703, 
                    "feed_share_from_session_user": 63925, 
                    "feed_share_from_session_cnt": 66489, 
                    "feed_share_from_feed_user": 18249, 
                    "feed_share_from_feed_cnt": 19319, 
                    "feed_share_from_other_user": 731, 
                    "feed_share_from_other_cnt": 775
               }, // Followed by all stat_date entries falling between "ref_date (mass send date) and the API call date" (but counting a maximum of 7 days)
           ]
       },// Followed by data for mass-sent articles whose ref_date (mass send date) falls between begin_date and end_date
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
    "Solution": "Error in AppSecret when retrieving access_token, or the access_token is invalid. Please verify the correctness of the AppSecret, or ensure you are calling the API for the appropriate Official Account."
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
