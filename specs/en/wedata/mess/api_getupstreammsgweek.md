# Get Weekly Message Sending Data

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getupstreammsgweek

This API is used to retrieve weekly message sending statistics.

The date label for each weekly data cycle is set to the first day of the week (the 1st of the month or Monday). You can only call this API to retrieve data for a specific cycle after that cycle has ended. For example, calling the monthly data API on December 1st with `begin_date` and `end_date` set to (November 1st – November 5th) allows you to retrieve the monthly data labeled as November 1st (i.e., the monthly data for November).

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getupstreammsgweek?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.datacube.getUpstreamMsgWeek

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
    "Description": "Start date (Format: yyyy-MM-dd)"
  },
  {
    "Parameter": "end_date",
    "Type": "string",
    "Required": "Yes",
    "Example": "2014-12-07",
    "Description": "End date (Must be the same day as the start date)"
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
    "Description": "The date of the data, which must be between \u0000INLINECODE_6\u0000 and \u0000INLINECODE_7\u0000"
  },
  {
    "Parameter": "msg_type",
    "Type": "number",
    "Description": "Message type, with the following definitions: 1 for Text, 2 for Image, 3 for Voice, 4 for Video, 6 for Third-party Application Messages (Link Messages)"
  },
  {
    "Parameter": "msg_user",
    "Type": "number",
    "Description": "The number of unique users who sent messages to the Official Account (Upstream Message Users)"
  },
  {
    "Parameter": "msg_count",
    "Type": "number",
    "Description": "The total number of messages sent to the Official Account (Upstream Messages)"
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{
  "begin_date": "2014-12-07",
  "end_date": "2014-12-08"
}
```

Response Example

``` json
{
  "list": [
    {
      "ref_date": "2014-12-07",
      "msg_type": 1,
      "msg_user": 282,
      "msg_count": 817
    }
  ]
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The \u0000INLINECODE_8\u0000 is incorrect when obtaining the \u0000INLINECODE_9\u0000, or the \u0000INLINECODE_10\u0000 is invalid. Please verify the correctness of your \u0000INLINECODE_11\u0000 and ensure you are calling the API for the correct Official Account."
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
