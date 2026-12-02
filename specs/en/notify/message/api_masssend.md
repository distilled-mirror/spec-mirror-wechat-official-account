# Mass Message Based on OpenID

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: massSend

This API is used to send mass messages based on a list of OpenIDs.

##### Originality Verification Before Mass Sending of Rich Media Messages

When developers call the mass message API to send rich media messages, WeChat compares the articles intended for mass sending with the articles in the Official Platform's Original Content Library. The verification results fall into the following categories:

- If the article currently prepared for mass sending does not match any article in the Original Content Library, it can be sent as a mass message.
- If the article currently prepared for mass sending matches an article in the Original Content Library, then:
  - If the original author allows reprinting of the article, it can be sent as a mass message. During mass sending, the style will be automatically replaced with that of the original article, and it will be automatically marked as a reprint with the source displayed. If you wish to modify the content or style of the original article, or do not want the reprint source to be displayed during mass sending, you may contact the original Official Account author, obtain authorization, and then proceed with mass sending.
  - If the original author does not allow reprinting of the article, it cannot be sent as a mass message. If you wish to reprint the article, you may contact the original Official Account author, obtain authorization, and then proceed with mass sending.

The mass message API adds a `send_ignore_reprint` parameter (default is 0). Developers can set the `send_ignore_reprint` parameter of the mass message API to specify whether to continue mass sending if the article to be sent is determined to be a reprint.

- When the `send_ignore_reprint` parameter is set to 1, if the article is determined to be a reprint and the original article allows reprinting, the mass sending operation will continue.
- When the `send_ignore_reprint` parameter is set to 0, if the article is determined to be a reprint, the mass sending operation will be stopped.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/message/mass/send?access_token=ACCESS_TOKEN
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
    "Parameter": "touser",
    "Type": "array",
    "Required": "Yes",
    "Description": "Specify the recipients of the rich media message, which is a list of OpenIDs. There must be at least 2 and up to 10,000 OpenIDs."
  },
  {
    "Parameter": "msgtype",
    "Type": "string",
    "Required": "Yes",
    "Description": "The message type for mass sending. Rich media message is mpnews, text message is text, voice is voice, music is music, image is image, video is video, and card/voucher is wxcard."
  },
  {
    "Parameter": "send_ignore_reprint",
    "Type": "number",
    "Required": "No",
    "Description": "Whether to continue mass sending if the rich media message is identified as a reprint. 1 indicates continuing mass sending (as a reprint), and 0 indicates stopping mass sending. This parameter defaults to 0."
  },
  {
    "Parameter": "mpnews",
    "Type": "object",
    "Required": "No",
    "Description": "Rich media message"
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
    "Description": "Card/voucher message"
  },
  {
    "Parameter": "clientmsgid",
    "Type": "string",
    "Required": "No",
    "Description": "The msgid for mass sending on the developer side. The length limit is 32 bytes. If not provided, the backend defaults to using the mass sending scope and a summary of the mass sending content as the clientmsgid."
  }
]
```

### Body.mpnews `Object Payload`

Rich media message

```json
[
  {
    "Parameter": "media_id",
    "Type": "string",
    "Required": "No",
    "Description": "The media_id of the rich media message for mass sending"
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
    "Description": "The media_id of the rich media message for mass sending"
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
    "Description": "The list of media_ids for the rich media messages for mass sending"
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
    "Description": "Enable comments (1 - Enabled, 0 - Disabled)"
  },
  {
    "Parameter": "only_fans_can_comment",
    "Type": "number",
    "Required": "No",
    "Description": "Only fans can comment (1 - Enabled, 0 - Disabled)"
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
    "Description": "The media_id of the rich media message for mass sending"
  },
  {
    "Parameter": "title",
    "Type": "string",
    "Required": "No",
    "Description": "Title"
  },
  {
    "Parameter": "description",
    "Type": "string",
    "Required": "No",
    "Description": "Description"
  }
]
```

### Body.wxcard `Object Payload`

Card/voucher message

```json
[
  {
    "Parameter": "card_id",
    "Type": "string",
    "Required": "No",
    "Description": "Card/voucher ID"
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
    "Description": "The media file type, which includes image, voice, video, and thumb (thumbnail). For rich media messages, use news."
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
    "Description": "The ID of the message sending task"
  },
  {
    "Parameter": "msg_data_id",
    "Type": "number",
    "Description": "The data ID of the message. This field only appears when mass sending rich media messages. It can be used to retrieve the corresponding rich media message data in the rich media analysis data API. It is the first half of the msgid field in the rich media analysis data API. See the description of the msgid field in the rich media analysis data API for details."
  }
]
```

## 4. Notes

1. The `media_id` for rich media messages must be obtained via [Upload Rich Media Material]() or the [Create Draft]() API.
2. Overseas WeChat Official Accounts only support sending rich media (mpnews) messages.
3. If the `media_id` is obtained via the [Create Draft]() API and involves mass sending across different days using the same `media_id`, different article message links will be generated. If you do not want to generate different article message links, you can retrieve the `msg_data_id` from the response data when the `media_id` is successfully used for mass sending, and then use `msg_data_id` instead of `media_id` for subsequent mass sending.
4. A successful return indicates that the mass sending task has been successfully submitted, but it does not mean the mass sending has finished. Therefore, there is still a possibility of exceptions during the subsequent sending process, such as messages being reviewed or server instability, which may result in users not receiving the messages. Additionally, mass sending tasks generally take a longer time to complete; please wait patiently.

#### Avoiding Duplicate Sends

When calling the mass message API, developers can actively set the `clientmsgid` parameter to avoid duplicate pushes.

During mass sending, the WeChat backend will check mass sending records within the last 24 hours. If a mass sending record already exists for this `clientmsgid`, the current mass sending request will be rejected, and the existing mass sending `msgid` will be returned. Developers can call the "Query Mass Message Sending Status" API to check the status of this mass sending record.

#### Event Push for Mass Sending Results

Since mass sending tasks may complete some time after submission, the mass message API only indicates whether the mass sending task was successfully submitted upon invocation. If the mass sending task is successfully submitted, an event will be pushed to the developer URL (callback URL) filled in on the Official Platform when the mass sending task ends.

> Note: Since completing a mass sending task entirely takes a significant amount of time, the mass sending result will be pushed when the task is about to finish. At this time, the data on the number of recipients may have some discrepancy with the actual situation.

The XML structure pushed is as follows (when sending is successful):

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

| Parameter     | Description |
| ------------- | ----------- |

| ToUserName      | The WeChat ID of the Official Account |
| FromUserName    | The WeChat ID of the Official Account Mass Message Assistant, which is mphelper |

| CreateTime            | Timestamp of creation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| MsgType               | Message type. Here it is `event`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

| Event                 | Event information. Here it is `MASSSENDJOBFINISH`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| MsgID                 | ID of the mass-sent message                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Status                | Result of the mass send. It can be "send success", "send fail", or "err(num)". However, even when it is "send success", a small number of users may fail to receive the message due to reasons such as blocking the Official Account or system errors. `err(num)` indicates the specific reason for the review failure. Possible cases are as follows: `err(10001)`: Suspected advertising, `err(20001)`: Suspected political content, `err(20004)`: Suspected social issues, `err(20002)`: Suspected pornography, `err(20006)`: Suspected illegal or criminal content, `err(20008)`: Suspected fraud, `err(20013)`: Suspected copyright infringement, `err(22000)`: Suspected mutual promotion, `err(21000)`: Suspected other violations, `err(93115)`: Non-standard use of public maps, `err(30001)`: System error during originality verification, and the user chose not to mass send if judged as a repost, `err(30002)`: Judged as not eligible for mass sending due to originality verification, `err(30003)`: Judged as a repost due to originality verification, and the user chose not to mass send if judged as a repost, `err(40001)`: Rejected by administrator, `err(40002)`: No response from the administrator within 30 minutes; timed out |

| TotalCount            | The number of followers under the specified tag_id; or the number of followers in the touser parameter                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| FilterCount           | The number of followers prepared for sending after filtering (filtering refers to exclusions based on specific regions or genders, user opt-out settings, or exceeding the daily limit of 4 messages per user). Generally, FilterCount is approximately equal to SentCount + ErrorCount                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| SentCount             | The number of followers to whom the message was sent successfully                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

| ErrorCount            | The number of followers for whom the message sending failed                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ResultList            | The verification results for each single graphic-text message                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

| ArticleIdx            | The index of the mass-sent article, starting from 1                                                                                                          |
| UserDeclareState      | The user's declaration status for the article. 0 indicates the user did not claim originality; 1 indicates the user claimed originality; 2 indicates the user declared it as a repost. |
| AuditState            | The system verification status. 0 indicates originality verification has not started; 1 indicates originality verification is in progress; 11 indicates originality verification passed; other values indicate originality verification failed. |

| OriginalArticleUrl    | The URL of the similar original article                                                                                                                                  |
| OriginalArticleType   | The type of the similar original article. 1 indicates an original article; 2 indicates a historical non-original article; 3 indicates news; 4 indicates blacklisted content. |

| CanReprint            | Whether reprinting is allowed                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| NeedReplaceContent    | Whether the content needs to be replaced with original content                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

| NeedShowReprintSource | Whether the reprint source needs to be indicated                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| CheckState            | Overall verification result. 1 - Not identified as a reprint, can be mass-sent; 2 - Identified as a reprint, can be mass-sent; 3 - Identified as a reprint, cannot be mass-sent                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

| ArticleUrl            | The URL of the article for mass sending                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

## 5. Code Example

Request Example

``` json
{
   "touser":["OPENID1", "OPENID2"],
    "msgtype": "text",
    "text": { "content": "hello from boxer."},
    "clientmsgid":"send_tag_2" 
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
    "Solution": "The access_token is invalid or not the latest one obtained. Please verify the validity of the access_token."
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
    "Error Code": "40031",
    "Error Description": "invalid openid list",
    "Solution": "Invalid list of openids."
  },
  {
    "Error Code": "40032",
    "Error Description": "invalid openid list size",
    "Solution": "Adjust the number of openids."
  },
  {
    "Error Code": "40066",
    "Error Description": "invalid url",
    "Solution": "URL does not exist."
  },
  {
    "Error Code": "40097",
    "Error Description": "invalid args",
    "Solution": "Parameter error."
  },
  {
    "Error Code": "40130",
    "Error Description": "invalid openid list size",
    "Solution": "The input parameters require at least 2 openids."
  },
  {
    "Error Code": "40228",
    "Error Description": "empty content",
    "Solution": "The message content is empty. Please check the parameters."
  },
  {
    "Error Code": "40229",
    "Error Description": "empty cover",
    "Solution": "The cover image is empty. Please check the parameters."
  },
  {
    "Error Code": "41001",
    "Error Description": "access_token missing",
    "Solution": "The access_token parameter is missing."
  },
  {
    "Error Code": "41040",
    "Error Description": "no",
    "Solution": "Does not meet the requirements for declaring originality"
  },
  {
    "Error Code": "42001",
    "Error Description": "access_token expired",
    "Solution": "The access_token has expired. Please check its validity period. Refer to the detailed mechanism description of access_token in \"Basic Support - Getting access_token\"."
  },
  {
    "Error Code": "42010",
    "Error Description": "masssend too fast",
    "Solution": "The operation is too fast. Please try again."
  },
  {
    "Error Code": "43002",
    "Error Description": "require POST method",
    "Solution": "Method call error. Please use the POST method."
  },
  {
    "Error Code": "44004",
    "Error Description": "empty content",
    "Solution": "The message content is empty. Please check the parameters."
  },
  {
    "Error Code": "45002",
    "Error Description": "content size out of limit",
    "Solution": "The message content exceeds the limit."
  },
  {
    "Error Code": "45009",
    "Error Description": "reach max api daily quota limit",
    "Solution": "The daily API call limit has been exceeded."
  },
  {
    "Error Code": "45011",
    "Error Description": "api minute-quota reach limit  mustslower  retry next minute",
    "Solution": "The API is being called too frequently. Please try again in a moment."
  },
  {
    "Error Code": "45061",
    "Error Description": "system busy, please try later",
    "Solution": "The system is busy. Please try again later."
  },
  {
    "Error Code": "45062",
    "Error Description": "has agreement ad. please use mp.weixin.qq.com",
    "Solution": "Advertising is enabled, so API mass sending is not supported"
  },
  {
    "Error Code": "45065",
    "Error Description": "clientmsgid exist",
    "Solution": "A mass send record with the same clientmsgid already exists. The returned data includes the msgid of the existing mass send task."
  },
  {
    "Error Code": "45066",
    "Error Description": "same clientmsgid retry too fast",
    "Solution": "The retry speed for the same clientmsgid is too fast. Please wait 1 minute before retrying."
  },
  {
    "Error Code": "45067",
    "Error Description": "clientmsgid size out of limit",
    "Solution": "The length of clientmsgid exceeds the limit."
  },
  {
    "Error Code": "45113",
    "Error Description": "This API has been unsupported. For more details, please view https://mp.weixin.qq.com/cgi-bin/announce?action=getannouncement&announce_id=11720505508vg7fd&version=&lang=zh_CN",
    "Solution": "Product messages and card/coupon publishing are no longer supported."
  },
  {
    "Error Code": "45162",
    "Error Description": "invalid msgtype",
    "Solution": "The msgtype parameter is incorrect."
  },
  {
    "Error Code": "48001",
    "Error Description": "api unauthorized",
    "Solution": "The API feature is not authorized. Please ensure the Official Account/Service Account has access to this interface. You can view API permissions in \"WeChat Official Platform Website - Developer Center\"."
  },
  {
    "Error Code": "48004",
    "Error Description": "api forbidden for irregularities view detail on mp.weixin.qq.com",
    "Solution": "The API interface is banned. Please log in to mp.weixin.qq.com for details."
  },
  {
    "Error Code": "48021",
    "Error Description": "no",
    "Solution": "The last save of this draft was automatically performed by the system; mass sending is not allowed."
  },
  {
    "Error Code": "53504",
    "Error Description": "need pass quiz",
    "Solution": "You must complete a quiz before publishing. Please proceed to the WeChat Official Platform Website to publish."
  },
  {
    "Error Code": "61007",
    "Error Description": "api is unauthorized to component",
    "Solution": "The corresponding permission set has not yet been authorized to the third-party platform."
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
    "Error Code": "9500002",
    "Error Description": "masssend task too much, system busy, please try later",
    "Solution": "The system is busy. Please try again later."
  },
  {
    "Error Code": "268488001",
    "Error Description": "system busy, please try later",
    "Solution": "The system is busy. Please try again later."
  }
]
```

## 7. Applicable Scope

This API supports 「Service Account (Certified Only)」 account type calls. Other account types cannot call unless otherwise specified.
