# Retrieve Daily Sharing Data for Published Content

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getarticleshare

This API is used to retrieve sharing metrics for all shared published content on a specific day.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getarticleshare?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: datacube.getarticleshare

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
    "Description": "Indicates whether the data is delayed. is_delay=false means the data is up-to-date."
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
    "Description": "Note: The msgid here is actually composed of msgid (the graphic-text message ID, which is the msg_data_id returned after calling the mass send/publish API) and index (the message sequence index). For example, 12003_3, where 12003 is the msgid (the ID of the mass send/publish message), and 3 is the index. Assuming the graphic-text message contains 5 articles (since it can be multi-article), 3 indicates the 3rd article out of the 5."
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
    "Parameter": "share_user",
    "Type": "number",
    "Example": "366",
    "Description": "Number of sharers"
  }
]
```

## 4. Notes

- Data storage starts from 2025-11-01; data for earlier dates is invalid.

- The date range supports querying only 1 day.

- If there are no changes in metrics for articles on the day, the returned data is empty.

- Data may be delayed; please refer to the data returned by the API.

- It is recommended to request data for the previous day after 8:00 AM.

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
            "detail": {
                "share_user": 366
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
    "Solution": "Incorrect AppSecret when retrieving access_token, or invalid access_token. Please verify the correctness of the AppSecret or ensure that the API is being called for the appropriate Official Account."
  },
  {
    "Error Code": "61500",
    "Error Description": "date format error",
    "Solution": "Invalid date format"
  },
  {
    "Error Code": "61501",
    "Error Description": "date range error",
    "Solution": "Date range exceeds API limit"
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
