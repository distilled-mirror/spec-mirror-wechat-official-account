# Mass Send by Tag

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: sendAll

This API is used to mass send messages based on tags.

##### Originality Verification for Mass Sending of Image-Text Messages

When developers call the mass sending API to send image-text messages, WeChat compares the articles prepared for mass sending with the articles in the Official Account Originality Library. The verification results are categorized as follows:

- If the article being mass sent does not match any article in the Originality Library, mass sending is allowed.
- If the article being mass sent matches an article in the Originality Library:
  - If the original author permits republication, mass sending is allowed. Upon mass sending, the article will automatically be formatted to match the original style, and it will be marked as republished with the source displayed. If you wish to modify the content or style of the original article, or if you want to hide the republication source during mass sending, you must contact the original Official Account author to obtain authorization before proceeding.
  - If the original author prohibits republication, mass sending is not allowed. If you wish to republish the article, you must contact the original Official Account author to obtain authorization before proceeding.

A new `send_ignore_reprint` parameter has been added to the mass sending API (default value is 0). Developers can configure the `send_ignore_reprint` parameter to specify whether to continue mass sending when an article is identified as a republication.

- When `send_ignore_reprint` is set to 1, if the article is identified as a republication and the original article allows republication, the mass sending process will continue.
- When `send_ignore_reprint` is set to 0, if the article is identified as a republication, the mass sending process will be stopped.

#### API Mass Sending Security Protection

For users who have enabled API mass sending protection, an administrator must confirm the mass sending after it has been sent to all users. If the administrator refuses or does not confirm within 30 minutes, the mass sending will fail. Users can disable the API mass sending protection feature via "Settings - Security Center - Risk Operation Protection."

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/message/mass/sendall?access_token=ACCESS_TOKEN
```

### Cloud Call

- Call Method: officialAccount.message.sendall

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
    "Parameter": "filter",
    "Type": "object",
    "Required": "Yes",
    "Description": "Used to set the recipients of the article message."
  },
  {
    "Parameter": "msgtype",
    "Type": "string",
    "Required": "Yes",
    "Description": "Type of the mass-sent message. For article messages, use mpnews; for text messages, use text; for voice messages, use voice; for music, use music; for images, use image; for videos, use mpvideo; and for coupons, use wxcard."
  },
  {
    "Parameter": "mpnews",
    "Type": "object",
    "Required": "No",
    "Description": "Article message"
  },
  {
    "Parameter": "text",
    "Type": "object",
    "Required": "No",
    "Description": "Text message"
  },
  {
    "Parameter": "voice",
    "Type": "object",
    "Required": "No",
    "Description": "Voice message"
  },
  {
    "Parameter": "images",
    "Type": "object",
    "Required": "No",
    "Description": "Image message"
  },
  {
    "Parameter": "mpvideo",
    "Type": "object",
    "Required": "No",
    "Description": "Video message"
  },
  {
    "Parameter": "wxcard",
    "Type": "object",
    "Required": "No",
    "Description": "Coupon message"
  },
  {
    "Parameter": "clientmsgid",
    "Type": "string",
    "Required": "No",
    "Description": "msg_id for mass sending on the developer side. The length is limited to 32 bytes. If not specified, the backend defaults to using a summary value of the mass sending scope and content as clientmsgid."
  }
]
```

### Body.filter `Object Payload`

Used to set the recipients of the article message.

```json
[
  {
    "Parameter": "is_to_all",
    "Type": "string",
    "Required": "No",
    "Description": "Used to set whether to send to all users. The value is true or false. If true, the message is mass-sent to all users; if false, it can be sent to users in a specific group based on tag_id."
  },
  {
    "Parameter": "tag_id",
    "Type": "string",
    "Required": "No",
    "Description": "tag_id of the tag for mass sending. See the user grouping API in User Management. If is_to_all is true, tag_id can be left empty."
  }
]
```

### Body.mpnews `Object Payload`

Article message

```json
[
  {
    "Parameter": "media_id",
    "Type": "string",
    "Required": "No",
    "Description": "media_id of the article message for mass sending"
  }
]
```

### Body.text `Object Payload`

Text message

```json
[
  {
    "Parameter": "content",
    "Type": "string",
    "Required": "No",
    "Description": "Text content"
  }
]
```

### Body.voice `Object Payload`

Voice message

```json
[
  {
    "Parameter": "media_id",
    "Type": "string",
    "Required": "No",
    "Description": "media_id of the article message for mass sending"
  }
]
```

### Body.images `Object Payload`

Image message

```json
[
  {
    "Parameter": "media_ids",
    "Type": "array",
    "Required": "No",
    "Description": "List of media_ids for article messages to be mass-sent"
  },
  {
    "Parameter": "recommend",
    "Type": "string",
    "Required": "No",
    "Description": "Recommendation text"
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Required": "No",
    "Description": "Title"
  },
  {
    "Parameter": "need_open_comment",
    "Type": "number",
    "Required": "No",
    "Description": "Enable comments (1 - enabled, 0 - disabled)"
  },
  {
    "Parameter": "only_fans_can_comment",
    "Type": "number",
    "Required": "No",
    "Description": "Only fans can comment (1 - enabled, 0 - disabled)"
  }
]
```

### Body.mpvideo `Object Payload`

Video message

```json
[
  {
    "Parameter": "media_id",
    "Type": "string",
    "Required": "No",
    "Description": "media_id of the article message for mass sending"
  }
]
```

### Body.wxcard `Object Payload`

Coupon message

```json
[
  {
    "Parameter": "card_id",
    "Type": "string",
    "Required": "No",
    "Description": "Coupon ID"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "type",
    "Type": "string",
    "Description": "Type of the media file. Includes image (image), voice (voice), video (video), and thumbnail (thumb). For news, it refers to article messages."
  },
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
    "Parameter": "msg_id",
    "Type": "number",
    "Description": "ID of the message sending task"
  },
  {
    "Parameter": "msg_data_id",
    "Type": "number",
    "Description": "Data ID of the message. This field appears only when mass sending article messages. It can be used in the article analytics API to retrieve data for the corresponding article message. It is the first part of the msgid field in the article analytics API. For details, see the description of the msgid field in the article analytics API."
  }
]
```

## 4. Notes

1. The `media_id` for image-text messages must be obtained via the [Add Temporary Material](/doc/service/api/material/temporary/api_uploadtempmedia.en.md) API or the [Add Draft](/doc/service/api/draftbox/draftmanage/api_draft_add.en.md) API.
2. If the `media_id` is obtained via the "Draft Box / Create New Draft" API, the `media_id` will become invalid after a successful mass send, and the backend draft will be automatically deleted.
3. Overseas WeChat Official Accounts only support sending image-text (mpnews) messages.
4. A successful return indicates that the mass sending task has been submitted successfully; it does not mean the mass sending has already been completed. Therefore, exceptions may still occur during the subsequent sending process, resulting in users not receiving messages, such as messages being subject to review, server instability, etc. Additionally, mass sending tasks generally take a relatively long time to complete. Please be patient.

#### Avoiding Duplicate Sending

When calling the mass sending API, developers can actively set the `clientmsgid` parameter to avoid duplicate pushes.

During mass sending, the WeChat backend will check mass sending records within the last 24 hours. If a mass sending record with the same `clientmsgid` already exists, the current mass sending request will be rejected, and the existing mass sending `msgid` will be returned. Developers can call the "Query Mass Send Message Status" API to check the status of this mass sending.

#### Event Push for Mass Sending Results

Since mass sending tasks may take some time to complete after submission, the mass sending API only provides feedback on whether the task was submitted successfully. If the mass sending task is submitted successfully, an event will be pushed to the developer URL (callback URL) configured on the Official Platform when the mass sending task ends.

> Note: Since mass sending tasks take a long time to fully complete, the mass sending results will be pushed when the task is nearly complete. The pushed recipient count data may have some discrepancies with the actual situation.

The pushed XML structure is as follows (when sending is successful):

```xml
<xml>
  <ToUserName><![CDATA[gh_4d00ed8d6399]]></ToUserName>
  <FromUserName><![CDATA[oV5CrjpxgaGXNHIQigzNlgLTnwic]]></FromUserName>
  <CreateTime>1481013459</CreateTime>
  <MsgType><![CDATA[event]]></MsgType>
  <Event><![CDATA[MASSSENDJOBFINISH]]></Event>
  <MsgID>1000001625</MsgID>
  <Status><![CDATA[err(30003)]]></Status>
  <TotalCount>0</TotalCount>
  <FilterCount>0</FilterCount>
  <SentCount>0</SentCount>
  <ErrorCount>0</ErrorCount>
  <CopyrightCheckResult>
    <Count>2</Count>
    <ResultList>
      <item>
        <ArticleIdx>1</ArticleIdx>
        <UserDeclareState>0</UserDeclareState>
        <AuditState>2</AuditState>
        <OriginalArticleUrl><![CDATA[Url_1]]></OriginalArticleUrl>
        <OriginalArticleType>1</OriginalArticleType>
        <CanReprint>1</CanReprint>
        <NeedReplaceContent>1</NeedReplaceContent>
        <NeedShowReprintSource>1</NeedShowReprintSource>
      </item>
      <item>
        <ArticleIdx>2</ArticleIdx>
        <UserDeclareState>0</UserDeclareState>
        <AuditState>2</AuditState>
        <OriginalArticleUrl><![CDATA[Url_2]]></OriginalArticleUrl>
        <OriginalArticleType>1</OriginalArticleType>
        <CanReprint>1</CanReprint>
        <NeedReplaceContent>1</NeedReplaceContent>
        <NeedShowReprintSource>1</NeedShowReprintSource>
      </item>
    </ResultList>
    <CheckState>2</CheckState>
  </CopyrightCheckResult>
  <ArticleUrlResult>
     <Count>1</Count>
     <ResultList>
       <item>
         <ArticleIdx>1</ArticleIdx>
         <ArticleUrl><![CDATA[Url]]></ArticleUrl>
       </item>
     </ResultList>
  </ArticleUrlResult>
</xml>
```

**Parameter Description**

| Parameter           | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |

| ToUserName            | WeChat ID of the Official Account                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| FromUserName          | WeChat ID of the Official Account Mass Messaging Assistant, which is mphelper                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

| CreateTime            | Timestamp of creation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| MsgType               | Message type, which is event in this context                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

| Event                 | Event information, which is MASSSENDJOBFINISH in this context                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| MsgID                 | ID of the mass-sent message                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Status                | Result of the mass send, which can be "send success", "send fail", or "err(num)". However, even when the status is "send success", a small number of users may fail to receive the message due to factors such as unsubscribing from the Official Account messages or system errors. err(num) indicates the specific reason for audit failure. Possible values include: err(10001): Suspected of advertising, err(20001): Suspected of political content, err(20004): Suspected of social content, err(20002): Suspected of pornographic content, err(20006): Suspected of illegal or criminal activity, err(20008): Suspected of fraud, err(20013): Suspected of copyright infringement, err(22000): Suspected of mutual promotion, err(21000): Suspected of other violations, err(93115): Improper use of public maps, err(30001): System error occurred during originality check and the user opted not to mass send if flagged as a repost, err(30002): Flagged by originality check as ineligible for mass sending, err(30003): Flagged by originality check as a repost and the user opted not to mass send if flagged as a repost, err(40001): Rejected by administrator, err(40002): No response from administrator within 30 minutes, timed out |

| TotalCount            | The number of fans under `tag_id`; or the number of fans in `touser`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| FilterCount           | The number of fans prepared for sending after filtering (filtering refers to exclusion based on specific regions, gender, user settings to refuse receipt, or the limit of receiving more than 4 messages). Generally, FilterCount is approximately equal to SentCount + ErrorCount                                                                                                                                                                                                                                                                                                                                                                                                   |
| SentCount             | The number of fans who successfully received the message                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

| ErrorCount            | The number of fans who failed to receive the message                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ResultList            | Verification results for each single image-text message                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

| ArticleIdx            | The index of the article in the mass send, starting from 1                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| UserDeclareState      | The state of the user's declaration for the article. 0 indicates the user has not declared originality; 1 indicates the user has declared originality; 2 indicates the user has declared it is a reprint                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| AuditState            | The system verification state. 0 indicates originality has not been verified yet; 1 indicates originality verification is in progress; 11 indicates originality verification passed; other values indicate originality verification failed                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

| OriginalArticleUrl    | The URL of the similar original article                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| OriginalArticleType   | The type of the similar original article. 1 indicates an original article; 2 indicates a historical non-original article; 3 indicates a news category; 4 indicates a blacklisted article category                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |

| CanReprint            | Whether reprinting is allowed                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| NeedReplaceContent    | Whether content needs to be replaced with original article content                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

| NeedShowReprintSource | Whether the reprint source needs to be specified                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| CheckState            | Overall verification result. 1 - Not identified as a reprint, mass sending is allowed; 2 - Identified as a reprint, mass sending is allowed; 3 - Identified as a reprint, mass sending is not allowed                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

| ArticleUrl            | URL of the mass-sent article                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

## 5. Code Example

### 5.1 Article message

Request Example

``` json
{
   "filter":{
      "is_to_all":false,
      "tag_id":2
   },
   "mpnews":{
      "media_id":"123dsdajkasd231jhksad"
   },
    "msgtype":"mpnews",
    "send_ignore_reprint":0
}
```

Response Example

``` json
{
   "errcode":0,
   "errmsg":"send job submission success",
   "msg_id":34182, 
   "msg_data_id": 206227730
}
```

### 5.2 Text message

Request Example

``` json
{
   "filter":{
      "is_to_all":false,
      "tag_id":2
   },
   "text":{
      "content":"CONTENT"
   },
    "msgtype":"text"
}
```

Response Example

``` json
{
   "errcode":0,
   "errmsg":"send job submission success",
   "msg_id":34182, 
   "msg_data_id": 206227730
}
```

### 5.3 Voice message

Request Example

``` json
{
   "filter":{
      "is_to_all":false,
      "tag_id":2
   },
   "voice":{
      "media_id":"123dsdajkasd231jhksad"
   },
    "msgtype":"voice"
}
```

Response Example

``` json
{
   "errcode":0,
   "errmsg":"send job submission success",
   "msg_id":34182, 
   "msg_data_id": 206227730
}
```

### 5.4 Image message

Request Example

``` json
{
   "filter":{
      "is_to_all":false,
      "tag_id":2
   },
   "images": {
      "media_ids": [
         "aaa",
         "bbb",
         "ccc"
      ],
      "recommend": "xxx",
      "title": "yyy",
      "need_open_comment": 1,
      "only_fans_can_comment": 0
   },
   "msgtype":"image"
}
```

Response Example

``` json
{
   "errcode":0,
   "errmsg":"send job submission success",
   "msg_id":34182, 
   "msg_data_id": 206227730
}
```

### 5.5 Video message

Request Example

``` json
{
   "filter":{
      "is_to_all":false,
      "tag_id":2
   },
   "mpvideo":{
      "media_id":"IhdaAQXuvJtGzwwc0abfXnzeezfO0NgPK6AQYShD8RQYMTtfzbLdBIQkQziv2XJc"
   },
    "msgtype":"mpvideo"
}
```

Response Example

``` json
{
   "errcode":0,
   "errmsg":"send job submission success",
   "msg_id":34182, 
   "msg_data_id": 206227730
}
```

### 5.6 Coupon message

Request Example

``` json
{
   "filter":{
    "is_to_all":false,
      "tag_id":"2"
   },
  "wxcard":{              
    "card_id":"123dsdajkasd231jhksad"         
    },
   "msgtype":"wxcard"
}
```

Response Example

``` json
{
   "errcode":0,
   "errmsg":"send job submission success",
   "msg_id":34182, 
   "msg_data_id": 206227730
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "The access_token is invalid or not the latest one. Please verify the validity of the access_token."
  },
  {
    "Error Code": "40007",
    "Error Description": "invalid media_id",
    "Solution": "Invalid media ID."
  },
  {
    "Error Code": "40008",
    "Error Description": "invalid message type",
    "Solution": "Invalid message type."
  },
  {
    "Error Code": "40066",
    "Error Description": "invalid url",
    "Solution": "URL does not exist."
  },
  {
    "Error Code": "40152",
    "Error Description": "invalid tag id",
    "Solution": "tag_id does not exist."
  },
  {
    "Error Code": "40215",
    "Error Description": "invalid image count",
    "Solution": "Reduce the number of images."
  },
  {
    "Error Code": "40227",
    "Error Description": "",
    "Solution": ""
  },
  {
    "Error Code": "40228",
    "Error Description": "empty content",
    "Solution": "Message content is empty. Please check the parameters."
  },
  {
    "Error Code": "40229",
    "Error Description": "empty cover",
    "Solution": "Cover image is empty. Please check the parameters."
  },
  {
    "Error Code": "41001",
    "Error Description": "access_token missing",
    "Solution": "Missing access_token parameter."
  },
  {
    "Error Code": "41040",
    "Error Description": "no",
    "Solution": "Does not meet the originality requirement for the declaration text."
  },
  {
    "Error Code": "42001",
    "Error Description": "access_token expired",
    "Solution": "access_token has expired. Please check the validity period of the access_token. For details, refer to \"Basic Support - Obtaining access_token\" for the mechanism description."
  },
  {
    "Error Code": "42010",
    "Error Description": "masssend too fast",
    "Solution": "Operation is too fast. Please retry."
  },
  {
    "Error Code": "43002",
    "Error Description": "require POST method",
    "Solution": "Method call error. Please use the POST method."
  },
  {
    "Error Code": "44004",
    "Error Description": "empty content",
    "Solution": "Message content is empty. Please check the parameters."
  },
  {
    "Error Code": "44009",
    "Error Description": "",
    "Solution": ""
  },
  {
    "Error Code": "45002",
    "Error Description": "content size out of limit",
    "Solution": "Message content exceeds the limit."
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "Daily API call limit exceeded."
  },
  {
    "Error Code": "45011",
    "Error Description": "api minute-quota reach limit  mustslower  retry next minute",
    "Solution": "API calls are too frequent. Please try again later."
  },
  {
    "Error Code": "45028",
    "Error Description": "has no masssend quota",
    "Solution": "The publishing quota for the current cycle has been exhausted."
  },
  {
    "Error Code": "45062",
    "Error Description": "has agreement ad. please use mp.weixin.qq.com",
    "Solution": "Advertising has been enabled; mass sending via API is not supported."
  },
  {
    "Error Code": "45065",
    "Error Description": "clientmsgid exist",
    "Solution": "A mass sending record with the same clientmsgid already exists. The response data contains the msgid of the existing mass sending task."
  },
  {
    "Error Code": "45066",
    "Error Description": "same clientmsgid retry too fast",
    "Solution": "Retry attempts with the same clientmsgid are too frequent. Please wait at least 1 minute before retrying."
  },
  {
    "Error Code": "45067",
    "Error Description": "clientmsgid size out of limit",
    "Solution": "clientmsgid length exceeds the limit."
  },
  {
    "Error Code": "45113",
    "Error Description": "This API has been unsupported. For more details, please view https://mp.weixin.qq.com/cgi-bin/announce?action=getannouncement&announce_id=11720505508vg7fd&version=&lang=zh_CN",
    "Solution": "Product messages and coupon publishing are no longer supported."
  },
  {
    "Error Code": "45159",
    "Error Description": "invalid tag id",
    "Solution": "Invalid tag_id."
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "API feature is not authorized. Please ensure the Official Account/Service Account has access to this API. You can check API permissions on the \"WeChat Official Accounts Platform - Developer Center\"."
  },
  {
    "Error Code": "48004",
    "Error Description": "api forbidden for irregularities view detail on mp.weixin.qq.com",
    "Solution": "API is blocked. Please log in to mp.weixin.qq.com for details."
  },
  {
    "Error Code": "48021",
    "Error Description": "auto-save draft can not preview/send, please save manually",
    "Solution": "The last save of this draft was automatic. Mass sending is not allowed. Please save the draft manually via the WeChat Official Accounts Platform or the Official Accounts Assistant app, then retry publishing."
  },
  {
    "Error Code": "48022",
    "Error Description": "api masssend not support api upload video",
    "Solution": "Videos uploaded via API cannot be published via API."
  },
  {
    "Error Code": "48023",
    "Error Description": "the account is banned",
    "Solution": "The current account is blocked."
  },
  {
    "Error Code": "50002",
    "Error Description": "user limited",
    "Solution": "User is restricted. The user account may be frozen or cancelled."
  },
  {
    "Error Code": "53504",
    "Error Description": "need pass quiz",
    "Solution": "A quiz must be completed before publishing. Please proceed to the WeChat Official Accounts Platform to publish."
  },
  {
    "Error Code": "61004",
    "Error Description": "access clientip is not registered",
    "Solution": "Third-party platform outbound IP is not configured."
  },
  {
    "Error Code": "61007",
    "Error Description": "api is unauthorized to component",
    "Solution": "The corresponding permission set has not been authorized to the third-party platform yet."
  },
  {
    "Error Code": "89504",
    "Error Description": "Mass sending is still in the approval process.",
    "Solution": "Please wait or contact the administrator for confirmation."
  },
  {
    "Error Code": "89505",
    "Error Description": "Mass sending has entered the administrator confirmation process.",
    "Solution": "Please wait or contact the administrator for confirmation."
  },
  {
    "Error Code": "268488001",
    "Error Description": "system busy, please try later",
    "Solution": "System is busy. Please try again later."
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
