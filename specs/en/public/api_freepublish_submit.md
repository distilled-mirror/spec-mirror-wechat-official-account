# Publish Draft

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: freepublish_submit

This API is used to submit and publish a draft article.

Developers must first save the graphic content as a draft, and then select the `media_id` of the draft to publish.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/freepublish/submit?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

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
    "Parameter": "media_id",
    "Type": "string",
    "Required": "Yes",
    "Example": "MEDIA_ID",
    "Description": "The \u0000INLINECODE_3\u0000 of the draft to be published."
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "errcode",
    "Type": "number",
    "Description": "Error code"
  },
  {
    "Parameter": "errmsg",
    "Type": "string",
    "Description": "Error message"
  },
  {
    "Parameter": "publish_id",
    "Type": "int",
    "Description": "ID of the publish task"
  },
  {
    "Parameter": "msg_data_id",
    "Type": "string",
    "Description": "Data ID of the message"
  }
]
```

## 4. Notes

Note: In normal cases, a successful call results in `errcode` being 0. This only indicates that the publish task has been submitted successfully, not that the publishing process is complete. Therefore, exceptions may still occur during the subsequent publishing process, leading to failure, such as failure of the original content declaration or rejection by platform review.

#### Event Push for Publishing Results

Since the publish task may take some time to complete after submission, the publish API only indicates whether the task was submitted successfully. If the submission is successful, an event will be pushed to the developer URL (callback URL) configured by the developer on the Official Account Platform when the publish task finishes.

Example of XML structure pushed upon success:

```xml
<xml> 
  <ToUserName><![CDATA[gh_4d00ed8d6399]]></ToUserName>  
  <FromUserName><![CDATA[oV5CrjpxgaGXNHIQigzNlgLTnwic]]></FromUserName>  
  <CreateTime>1481013459</CreateTime>
  <MsgType><![CDATA[event]]></MsgType>
  <Event><![CDATA[PUBLISHJOBFINISH]]></Event>
  <PublishEventInfo>
    <publish_id>2247503051</publish_id>
    <publish_status>0</publish_status>
    <article_id><![CDATA[b5O2OUs25HBxRceL7hfReg-U9QGeq9zQjiDvy
WP4Hq4]]></article_id>
    <article_detail>
      <count>1</count>
      <item>
        <idx>1</idx>
        <article_url><![CDATA[ARTICLE_URL]]></article_url>
      </item>
    </article_detail>
  </PublishEventInfo>
</xml>
```

Example when original content review fails:

```xml
<xml> 
  <ToUserName><![CDATA[gh_4d00ed8d6399]]></ToUserName>  
  <FromUserName><![CDATA[oV5CrjpxgaGXNHIQigzNlgLTnwic]]></FromUserName>  
  <CreateTime>1481013459</CreateTime>
  <MsgType><![CDATA[event]]></MsgType>
  <Event><![CDATA[PUBLISHJOBFINISH]]></Event>
  <PublishEventInfo>
    <publish_id>2247503051</publish_id>
    <publish_status>2</publish_status>
    <fail_idx>1</fail_idx>
    <fail_idx>2</fail_idx>
  </PublishEventInfo>
</xml>
```

Return Parameter Description

| Parameter         | Description                                                                          |
| --------------- | ---------------------------------------------------------------------------------- |
| ToUserName      | The ghid of the Official Account                                                     |
| FromUserName    | The openid of the Official Account Mass Send Assistant, which is mphelper                 |
| CreateTime      | Timestamp of creation                                                              |
| MsgType         | Message type, which is event in this case                                             |
| Event           | Event information, which is PUBLISHJOBFINISH in this case                             |
| publish_id      | ID of the publish task                                                           |
| publish_status  | Publishing status, 0: Success, 1: Publishing, 2: Original content failure, 3: General failure, 4: Platform review rejection, 5: User deleted all articles after success, 6: System banned all articles after success |
| article_id      | Returned when the publishing status is 0 (i.e., success), it is the article_id of the graphic article, usable in the "Customer Service Message" scenario                    |
| count           | Returned when the publishing status is 0 (i.e., success), it is the number of articles                             |
| idx             | Returned when the publishing status is 0 (i.e., success), it is the index corresponding to the article                     |
| article_url     | Returned when the publishing status is 0 (i.e., success), it is the permanent link of the graphic article                     |
| fail_idx        | Returned when the publishing status is 2 or 4, it is the index of the article that failed review, where the first article is 1; empty for other publishing statuses           |

## 5. Code Example

Request Example

``` json
{
  "media_id": "MEDIA_ID"
}
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "publish_id": "100000001"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "ok",
    "Solution": "Success"
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "The API feature is not authorized. Please ensure that the Official Account/Service Account has obtained this API permission. You can check API permissions in \"Official Account Platform Website - Developer Center\"."
  },
  {
    "Error Code": "53503",
    "Error Description": "This draft failed the publishing check",
    "Solution": "Please check the draft information"
  },
  {
    "Error Code": "53504",
    "Error Description": "Please go to the Official Account Platform website to use the draft",
    "Solution": "Please go to the Official Account Platform website to use the draft"
  },
  {
    "Error Code": "53505",
    "Error Description": "Please save manually first before publishing",
    "Solution": "Please go to the Official Account Platform website and save manually before publishing"
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "Certified Only",
    "Service Account": "✔"
  }
]
```

- Certified Only：Only certified enterprise accounts are allowed to call. Uncertified or non-certifiable accounts cannot call。
- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.

Note: Starting July 2025, API invocation permissions will be revoked for individual entity accounts, unverified corporate entity accounts, and accounts that do not support verification.
