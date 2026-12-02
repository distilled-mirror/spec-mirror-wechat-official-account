# Obtain Summary Data of Published Content

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getbizsummary

This API is used to retrieve summary data of content published by a specific account within a selected date range.
- The statistical method is to provide overview data for daily content metrics during the period from [start date] to [end date] (including both start and end dates).

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getbizsummary?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: datacube.getbizsummary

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
    "Description": "End date (maximum: yesterday)"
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
    "Example": "-",
    "Description": "List of article data for the specified date"
  },
  {
    "Parameter": "is_delay",
    "Type": "boolean",
    "Example": "false",
    "Description": "Indicates whether there are data delays. \u0000INLINECODE_3\u0000 means the data is up-to-date."
  }
]
```

">

### Res.list(Array) `Object Payload`

List of article data for the specified date

```json
[
  {
    "Parameter": "ref_date",
    "Type": "string",
    "Example": "2025-11-01",
    "Description": "Statistical date"
  },
  {
    "Parameter": "detail",
    "Type": "object",
    "Example": "-",
    "Description": "Detailed data for each article"
  }
]
```

__detail">

### Res.list(Array).detail `Object Payload`

Detailed data for each article

```json
[
  {
    "Parameter": "read_user",
    "Type": "number",
    "Example": "4123",
    "Description": "Number of readers (i.e., the total number of readers from all sources in \u0000INLINECODE_6\u0000)"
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
    "Description": "Number of shares"
  },
  {
    "Parameter": "zaikan_user",
    "Type": "number",
    "Example": "191",
    "Description": "Number of likes"
  },
  {
    "Parameter": "like_user",
    "Type": "number",
    "Example": "386",
    "Description": "Number of thumbs-ups"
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
    "Description": "Number of WeChat favorites"
  },
  {
    "Parameter": "redirect_ori_page_user",
    "Type": "number",
    "Example": "369",
    "Description": "Number of users who redirected to the original article"
  },
  {
    "Parameter": "send_page_count",
    "Type": "number",
    "Example": "512",
    "Description": "Number of published articles"
  }
]
```

__detail__read_user_source">

### Res.list(Array).detail.read_user_source `Object Payload`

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
    "Example": "全部",
    "Description": "Sources of reading scenarios. Include the following scenarios:\nAll, Official Account Messages, Chat Sessions, Moments, Official Account Homepage, Others, Recommendations, Search"
  }
]
```

## 4. Notes

- The data storage starts from November 1, 2025. Data prior to this date is invalid.
- The maximum query duration for the date range is 30 days.
- There may be delays in data availability; please refer to the actual data returned by the API.
- It is recommended to request data from the previous day after 8:00 AM the next day.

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
            "detail": {
                "read_user": 4123,
                "read_user_source": [
                     {
                        "user_count": 4123,
                        "scene_desc": "All"
                    },
                    {
                        "user_count": 234,
                        "scene_desc": "Official Account Messages"
                    }
                ],
                "share_user": 366,
                "zaikan_user": 191,
                "like_user": 386,
                "comment_count": 33,
                "collection_user": 233,
                "redirect_ori_page_user": 369,
                "send_page_count": 512
            }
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
    "Solution": "The system is busy. Developers are advised to try again later."
  },
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Successful"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "An error occurred when obtaining \u0000INLINECODE_8\u0000 due to an incorrect \u0000INLINECODE_9\u0000, or the \u0000INLINECODE_10\u0000 is invalid. Developers should verify the correctness of the \u0000INLINECODE_11\u0000 or ensure that the API is being called for the correct official account."
  },
  {
    "Error Code": "61500",
    "Error Description": "date format error",
    "Solution": "Incorrect date format"
  },
  {
    "Error Code": "61501",
    "Error Description": "date range error",
    "Solution": "The date range exceeds the API's limits"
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
