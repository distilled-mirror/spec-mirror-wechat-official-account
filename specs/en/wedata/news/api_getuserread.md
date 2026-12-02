# Retrieve Overview Data for Article Views

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getuserread

This API is used to retrieve overview data for article views.

Starting from February 28, 2020, the middle page view and share data uniformly provide the `user_source` field to distinguish between  and  data. For details, please refer to the parameter descriptions at the bottom of the document. Original page views and favorites only provide  data.

**Note: This API is no longer maintained. Please replace it with the new APIs below as soon as possible**:

[Retrieve Daily View Data for Published Articles](api_getarticleread)

[Retrieve Daily Share Data for Published Articles](api_getarticleshare)

[Retrieve Overall Summary Data for Published Articles](api_getbizsummary)

[Retrieve Detailed Data for Published Articles](api_getarticletotaldetail)

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/datacube/getuserread?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.datacube.getUserRead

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
    "Description": "End date (the maximum value is yesterday)"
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
    "Description": "The date of the data, which must be between begin_date and end_date."
  },
  {
    "Parameter": "user_source",
    "Type": "number",
    "Description": "The source from which users entered to read the article. 99999999: All; 0: Session; 1: Friends; 2: Moments; 4: Message History; 5: Others; 6: Look Around; 7: Search."
  },
  {
    "Parameter": "int_page_read_user",
    "Type": "number",
    "Description": "The number of unique readers on the article page (the page entered by clicking the mass-sent article card)."
  },
  {
    "Parameter": "int_page_read_count",
    "Type": "number",
    "Description": "The total number of reads on the article page."
  },
  {
    "Parameter": "ori_page_read_user",
    "Type": "number",
    "Description": "The number of unique readers on the original page (the page entered by clicking \"Read Original\" on the article page). This data is 0 if there is no original page."
  },
  {
    "Parameter": "ori_page_read_count",
    "Type": "number",
    "Description": "The total number of reads on the original page."
  },
  {
    "Parameter": "share_user",
    "Type": "number",
    "Description": "The number of users who shared the article."
  },
  {
    "Parameter": "share_count",
    "Type": "number",
    "Description": "The total number of shares."
  },
  {
    "Parameter": "add_to_fav_user",
    "Type": "number",
    "Description": "The number of users who favorited the article."
  },
  {
    "Parameter": "add_to_fav_count",
    "Type": "number",
    "Description": "The total number of favorites."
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
   "list": [ 
       { 
           "ref_date": "2020-02-18", 
           "user_source":99999999
           "int_page_read_user": 545497, 
           "int_page_read_count": 856093, 
           "ori_page_read_user": 191, 
           "ori_page_read_count": 240, 
           "share_user": 22603, 
           "share_count": 28487, 
           "add_to_fav_user": 3163, 
           "add_to_fav_count": 3841
       },
       { 
           "ref_date": "2020-02-18", 
           "user_source":0
           "int_page_read_user": 381272, 
           "int_page_read_count": 646629, 
           "ori_page_read_user": 0, 
           "ori_page_read_count": 0, 
           "share_user": 13110, 
           "share_count": 16469, 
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
    "Solution": "The system is busy. Please try again later."
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The AppSecret is incorrect when retrieving the access_token, or the access_token is invalid. Please verify the correctness of the AppSecret or ensure that the API is being called for the correct Official Account."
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
