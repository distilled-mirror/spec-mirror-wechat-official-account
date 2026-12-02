# Get daily reading data for published content

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getarticleread

This API is used to retrieve the reading metrics for all published content that received reads on a specific day.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getarticleread?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: datacube.getarticleread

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
    "Example": "-",
    "Description": "List of article data within the date range"
  },
  {
    "Parameter": "is_delay",
    "Type": "boolean",
    "Example": "false",
    "Description": "Whether the data is delayed. is_delay=false indicates the data is up-to-date."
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
    "Description": "Statistical date"
  },
  {
    "Parameter": "msgid",
    "Type": "string",
    "Example": "2247490098_1",
    "Description": "Note: The msgid here is actually composed of the msgid (the ID of the graphic message, which is the msg_data_id returned after calling the mass send/publish API) and the index (the message order index). For example, 12003_3, where 12003 is the msgid, i.e., the ID of the mass send/publish message; 3 is the index. Assuming the graphic message of that mass send/publish contains 5 articles (as it can be a multi-article graphic message), 3 indicates the 3rd article out of the 5."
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
    "Description": "Number of readers (i.e., the number of readers in read_user_source where the source is \"All\")"
  },
  {
    "Parameter": "read_user_source",
    "Type": "objarray",
    "Example": "-",
    "Description": "Reading data (including sources)"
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
    "Example": "All",
    "Description": "Reading scene sources. Includes the following scenes:\nAll, Official Account messages, Chat sessions, Moments, Official Account homepage, Others, Recommended, WeChat Search"
  }
]
```

## 4. Notes

- Data storage starts from 2025-11-01. Data for dates prior to this is invalid.

- The date range only supports querying for 1 day.

- If no article metrics changed on that day, the returned data will be empty.

- Data may have a delay. Please refer to the data returned by the API.

- It is recommended to request the data for the previous day after 8:00 AM.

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
            "msgid": "10000050_1",
            "detail": {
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
                ]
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
    "Solution": "System is busy. Please wait and try again later."
  },
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "AppSecret is incorrect when obtaining access_token, or access_token is invalid. Please carefully verify the correctness of the AppSecret, or check whether you are calling the API for the correct Official Account."
  },
  {
    "Error Code": "61500",
    "Error Description": "date format error",
    "Solution": "Invalid date format"
  },
  {
    "Error Code": "61501",
    "Error Description": "date range error",
    "Solution": "Date range exceeds the API limit"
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
