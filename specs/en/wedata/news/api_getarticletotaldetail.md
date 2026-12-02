# Retrieve detailed data for published content

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getarticletotaldetail

This API is used to retrieve detailed data for all content published within the selected date range.
- The returned data includes all content published during the period [Start Date - End Date] (inclusive of both start and end dates).
- The statistics method is: the sum of daily metric data generated for each piece of published content within the statistical period (up to 30 days maximum).

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getarticletotaldetail?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: datacube.getarticletotaldetail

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
    "Example": "2025-11-01",
    "Description": "Start date (YYYY-MM-DD)"
  },
  {
    "Parameter": "end_date",
    "Type": "string",
    "Required": "Yes",
    "Example": "2025-11-01",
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
    "Description": "List of article data within the date range"
  },
  {
    "Parameter": "is_delay",
    "Type": "boolean",
    "Description": "Indicates whether the data is delayed. is_delay=false indicates that the data is up to date."
  }
]
```

">

### Res.list(Array) `Object Payload`

List of article data within the date range

```json
[
  {
    "Parameter": "ref_date",
    "Type": "string",
    "Example": "2025-11-01",
    "Description": "Article publication date"
  },
  {
    "Parameter": "msgid",
    "Type": "string",
    "Example": "2247490098_1",
    "Description": "Note: The msgid here is actually composed of msg_data_id (message data ID, which is also the msg_data_id returned after calling the mass send/publish API) and index (message index). For example, 12003_3, where 12003 is the msg_data_id, i.e., the ID of the message data for a single mass send/publish event; 3 is the index. Assuming the image-text message for this mass send/publish contains 5 articles (since it can be multi-image-text), 3 represents the 3rd of the 5 articles."
  },
  {
    "Parameter": "publish_type",
    "Type": "number",
    "Example": "0",
    "Description": "Publish type, 0: Notified; 1: Notification not enabled;"
  },
  {
    "Parameter": "detail_list",
    "Type": "objarray",
    "Example": "-",
    "Description": "Detailed data for each article"
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Example": "-",
    "Description": "Article title"
  },
  {
    "Parameter": "content_url",
    "Type": "string",
    "Example": "-",
    "Description": "Article link"
  }
]
```

__detail_list">

### Res.list(Array).detail_list `Object Payload`

Detailed data for each article

```json
[
  {
    "Parameter": "stat_date",
    "Type": "string",
    "Example": "2025-11-01",
    "Description": "Statistical date. The following statistical data is the sum of all newly generated metric data during the period [Publication Date - Statistical Date] (inclusive of both start and end dates)."
  },
  {
    "Parameter": "read_user",
    "Type": "number",
    "Example": "4123",
    "Description": "Number of readers (i.e., the number of readers where the source in read_user_source is 'All')"
  },
  {
    "Parameter": "read_user_source",
    "Type": "objarray",
    "Example": "",
    "Description": "Reading data (including sources)"
  },
  {
    "Parameter": "share_user",
    "Type": "number",
    "Example": "366",
    "Description": "Number of sharers"
  },
  {
    "Parameter": "zaikan_user",
    "Type": "number",
    "Example": "191",
    "Description": "Number of heart likes"
  },
  {
    "Parameter": "like_user",
    "Type": "number",
    "Example": "386",
    "Description": "Number of thumb likes"
  },
  {
    "Parameter": "comment_count",
    "Type": "number",
    "Example": "33",
    "Description": "Number of comments"
  },
  {
    "Parameter": "collection_user",
    "Type": "number",
    "Example": "233",
    "Description": "Number of WeChat collections"
  },
  {
    "Parameter": "praise_money",
    "Type": "number",
    "Example": "361",
    "Description": "Appreciation amount, in fen (cents)"
  },
  {
    "Parameter": "read_subscribe_user",
    "Type": "number",
    "Example": "327",
    "Description": "Number of followers after reading"
  },
  {
    "Parameter": "read_delivery_rate",
    "Type": "number",
    "Example": "0.0271002",
    "Description": "Read delivery rate"
  },
  {
    "Parameter": "read_finish_rate",
    "Type": "number",
    "Example": "0.6304348",
    "Description": "Read completion rate"
  },
  {
    "Parameter": "read_avg_activetime",
    "Type": "number",
    "Example": "1.0588236",
    "Description": "Average reading duration, in minutes"
  },
  {
    "Parameter": "read_jump_position",
    "Type": "objarray",
    "Example": "-",
    "Description": "User drop-off position"
  }
]
```

__detail_list__read_user_source">

### Res.list(Array).detail_list.read_user_source `Object Payload`

Reading data (including sources)

```json
[
  {
    "Parameter": "user_count",
    "Type": "number",
    "Example": "4123",
    "Description": "Number of readers"
  },
  {
    "Parameter": "scene_desc",
    "Type": "string",
    "Example": "All",
    "Description": "Source of reading scenes. Includes the following scenes:\nAll, Official Account messages, Chat sessions, Moments, Official Account homepage, Others, Recommendations, Search"
  }
]
```

__detail_list__read_jump_position">

### Res.list(Array).detail_list.read_jump_position `Object Payload`

User drop-off position

```json
[
  {
    "Parameter": "position",
    "Type": "number",
    "Example": "1",
    "Description": "User drop-off position, 1-[0~20%], 2-[20%~40%], 3-[40%~60%], 4-[60%~80%], 5-[80%~100%]. Where position=1 indicates that users dropped off when the article progress was 0~20%, similarly position=3 indicates that users dropped off when the article progress was 40%~60%"
  },
  {
    "Parameter": "rate",
    "Type": "number",
    "Example": "0.5304147",
    "Description": "Proportion of users at the current drop-off position"
  }
]
```

## 4. Notes

- Data storage begins from 2025-11-01. Data for earlier dates is invalid.

- The date range only supports querying a 1-day period.

- For each article, data is only counted within 30 days from the publication date (for example, content published on 2025-11-01 is counted up to a maximum of 2025-11-30).

- If no articles were published within the selected date, the returned data will be empty.

- There may be a delay in data updates. Please refer to the data returned by the API.

## 5. Code Example

Request Example

```json
{
    "begin_date": "2025-11-01",
    "end_date": "2025-11-01"
}
```

Response Example

```json
{
    "list": [
        {
            "ref_date": "2025-11-01",
            "msgid": "2247490098_1",
            "publish_type": 0,
            "title": "Title",
            "content_url": "https://...",
            "detail_list": [
                {
                    "stat_date": "2025-11-01",
                    "read_user": 4123,
                    "read_user_source": [
                        {
                            "user_count": 4123,
                            "scene_desc": "All"
                        },
                        {
                            "user_count": 234,
                            "scene_desc": "Official Account messages"
                        }
                    ],
                    "share_user": 366,
                    "zaikan_user": 191,
                    "like_user": 386,
                    "comment_count": 33,
                    "collection_user": 233,
                    "praise_money": 361,
                    "read_subscribe_user": 327,
                    "read_delivery_rate": 0.0271002,
                    "read_finish_rate": 0.6304348,
                    "read_avg_activetime": 1.0588236,
                    "read_jump_position": [
                        {
                            "position": 1,
                            "rate": 0.5304147
                        },
                        {
                            "position": 2,
                            "rate": 0.1023412
                        }
                    ]
                },
                {
                    "stat_date": "2025-11-02",
                    "read_user": 4125,
                    "read_user_source": [
                        {
                            "user_count": 4125,
                            "scene_desc": "All"
                        },
                        {
                            "user_count": 236,
                            "scene_desc": "Official Account messages"
                        }
                    ],
                    "share_user": 366,
                    "zaikan_user": 195,
                    "like_user": 389,
                    "comment_count": 33,
                    "collection_user": 235,
                    "praise_money": 362,
                    "read_subscribe_user": 337,
                    "read_delivery_rate": 0.0271002,
                    "read_finish_rate": 0.6304348,
                    "read_avg_activetime": 1.0588236,
                    "read_jump_position": [
                        {
                            "position": 1,
                            "rate": 0.5304147
                        },
                        {
                            "position": 2,
                            "rate": 0.1023412
                        }
                    ]
                }
            ]
        }
    ],
    "is_delay": "false"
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
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret is incorrect when obtaining access_token, or access_token is invalid. Please carefully verify the correctness of the AppSecret, or check if you are calling the API for the correct Official Account."
  },
  {
    "Error Code": "61500",
    "Error Description": "date format error",
    "Solution": "Invalid date format"
  },
  {
    "Error Code": "61501",
    "Error Description": "date range error",
    "Solution": "The date range exceeds the API limit."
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
