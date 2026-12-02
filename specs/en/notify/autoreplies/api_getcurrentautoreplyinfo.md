# Get auto-reply rules

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: getCurrentAutoreplyInfo

Retrieve the auto-reply rules currently used by the Official Account, including auto-replies after follow-up, message auto-replies, and keyword auto-replies.

1. Third-party platform developers can use this API to check the auto-reply configuration of an Official Account immediately after the account authorizes the business to them.
2. This API can only retrieve auto-reply rules configured in the Auto-Reply feature on the Official Platform website. If the Official Account implements auto-replies through custom development or via a third-party platform developer, these rules cannot be retrieved.
3. Both verified and unverified Service Accounts and Subscribed Accounts, as well as API test accounts, have permissions to use this API.
4. According to the Official Account login authorization mechanism of third-party platforms, this API belongs to the Message and Menu permission set.
5. The images, audio, and videos returned by this API are temporary media (temporary media IDs are different each time they are retrieved and are valid for 3 days; use the Media Management - Get Temporary Media API to retrieve them). The article messages returned by this API are permanent media (use the Media Management - Get Permanent Media API to retrieve them).

## 1. Call Method

### HTTPS Call

```bash
GET https://api.weixin.qq.com/cgi-bin/get_current_autoreply_info?access_token=ACCESS_TOKEN
```

### Cloud Call

- This API does not support cloud call.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 1, 3, 15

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

None

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "is_add_friend_reply_open",
    "Type": "number",
    "Description": "Whether the auto-reply after follow-up is enabled (0 - Disabled, 1 - Enabled)"
  },
  {
    "Parameter": "is_autoreply_open",
    "Type": "number",
    "Description": "Whether the message auto-reply is enabled (0 - Disabled, 1 - Enabled)"
  },
  {
    "Parameter": "add_friend_autoreply_info",
    "Type": "object",
    "Description": "Information for the auto-reply after follow-up"
  },
  {
    "Parameter": "message_default_autoreply_info",
    "Type": "object",
    "Description": "Information for the message auto-reply"
  },
  {
    "Parameter": "keyword_autoreply_info",
    "Type": "object",
    "Description": "Information for keyword auto-replies"
  }
]
```

### Res.add_friend_autoreply_info `Object Payload`

Information for the auto-reply after follow-up

```json
[
  {
    "Parameter": "type",
    "Type": "string",
    "Example": "text",
    "Description": "The type of auto-reply. The types for auto-reply after follow-up and message auto-reply only support text (\u0000INLINECODE_4\u0000), image (\u0000INLINECODE_5\u0000), audio (\u0000INLINECODE_6\u0000), and video (\u0000INLINECODE_7\u0000). Keyword auto-replies also support article messages (\u0000INLINECODE_8\u0000).",
    "Enum": "text\nimg\nvoice\nvideo\nnews"
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Example": "Example text",
    "Description": "For the text type, \u0000INLINECODE_9\u0000 is the text content. For article, image, audio, and video types, \u0000INLINECODE_10\u0000 is the \u0000INLINECODE_11\u0000.",
    "Enum": "-"
  }
]
```

### Res.message_default_autoreply_info `Object Payload`

Information for the message auto-reply

```json
[
  {
    "Parameter": "type",
    "Type": "string",
    "Example": "text",
    "Description": "The type of auto-reply. The types for auto-reply after follow-up and message auto-reply only support text (\u0000INLINECODE_13\u0000), image (\u0000INLINECODE_14\u0000), audio (\u0000INLINECODE_15\u0000), and video (\u0000INLINECODE_16\u0000). Keyword auto-replies also support article messages (\u0000INLINECODE_17\u0000).",
    "Enum": "text\nimg\nvoice\nvideo\nnews"
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Example": "Example text",
    "Description": "For the text type, \u0000INLINECODE_18\u0000 is the text content. For article, image, audio, and video types, \u0000INLINECODE_19\u0000 is the \u0000INLINECODE_20\u0000.",
    "Enum": "-"
  }
]
```

### Res.keyword_autoreply_info `Object Payload`

Information for keyword auto-replies

```json
[
  {
    "Parameter": "list",
    "Type": "objarray",
    "Description": "List of auto-replies"
  }
]
```

">

### Res.keyword_autoreply_info.list(Array) `Object Payload`

List of auto-replies

```json
[
  {
    "Parameter": "rule_name",
    "Type": "string",
    "Description": "Rule name"
  },
  {
    "Parameter": "create_time",
    "Type": "number",
    "Description": "Creation time"
  },
  {
    "Parameter": "reply_mode",
    "Type": "string",
    "Description": "Reply mode. \u0000INLINECODE_23\u0000 means reply to all matches, \u0000INLINECODE_24\u0000 means randomly reply with one item."
  },
  {
    "Parameter": "keyword_list_info",
    "Type": "objarray",
    "Description": "List of matching keywords"
  },
  {
    "Parameter": "reply_list_info",
    "Type": "objarray",
    "Description": "List of replies"
  }
]
```

__keyword_list_info">

### Res.keyword_autoreply_info.list(Array).keyword_list_info `Object Payload`

List of matching keywords

```json
[
  {
    "Parameter": "type",
    "Type": "string",
    "Example": "text",
    "Description": "The type of auto-reply. The types for auto-reply after follow-up and message auto-reply only support text (\u0000INLINECODE_26\u0000), image (\u0000INLINECODE_27\u0000), audio (\u0000INLINECODE_28\u0000), and video (\u0000INLINECODE_29\u0000).",
    "Enum": "text\nimg\nvoice\nvideo"
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Example": "Example text",
    "Description": "For the text type, \u0000INLINECODE_30\u0000 is the text content. For article, image, audio, and video types, \u0000INLINECODE_31\u0000 is the \u0000INLINECODE_32\u0000.",
    "Enum": "-"
  },
  {
    "Parameter": "match_mode",
    "Type": "string",
    "Example": "contain",
    "Description": "Match mode. \u0000INLINECODE_33\u0000 means the message contains the keyword, \u0000INLINECODE_34\u0000 means the message content must be strictly identical to the keyword.",
    "Enum": "-"
  }
]
```

__reply_list_info">

### Res.keyword_autoreply_info.list(Array).reply_list_info `Object Payload`

List of replies

```json
[
  {
    "Parameter": "type",
    "Type": "string",
    "Example": "text",
    "Description": "The type of auto-reply. The types for auto-reply after follow-up and message auto-reply only support text (\u0000INLINECODE_36\u0000), image (\u0000INLINECODE_37\u0000), audio (\u0000INLINECODE_38\u0000), and video (\u0000INLINECODE_39\u0000). Keyword auto-replies also support article messages (\u0000INLINECODE_40\u0000).",
    "Enum": "text\nimg\nvoice\nvideo\nnews"
  },
  {
    "Parameter": "content",
    "Type": "string",
    "Example": "Example text",
    "Description": "For the text type, \u0000INLINECODE_41\u0000 is the text content. For article, image, audio, and video types, \u0000INLINECODE_42\u0000 is the \u0000INLINECODE_43\u0000.",
    "Enum": "-"
  },
  {
    "Parameter": "news_info",
    "Type": "object",
    "Example": "-",
    "Description": "Information for article messages",
    "Enum": "-"
  }
]
```

__reply_list_info__news_info">

### Res.keyword_autoreply_info.list(Array).reply_list_info.news_info `Object Payload`

Information for article messages

```json
[
  {
    "Parameter": "list",
    "Type": "objarray",
    "Description": "List of article messages"
  }
]
```

__reply_list_info__news_info__list">

### Res.keyword_autoreply_info.list(Array).reply_list_info.news_info.list `Object Payload`

List of article messages

```json
[
  {
    "Parameter": "title",
    "Type": "string",
    "Description": "Title of the article message"
  },
  {
    "Parameter": "digest",
    "Type": "string",
    "Description": "Digest"
  },
  {
    "Parameter": "author",
    "Type": "string",
    "Description": "Author"
  },
  {
    "Parameter": "show_cover",
    "Type": "number",
    "Description": "Whether to display the cover image, 0 for no, 1 for yes"
  },
  {
    "Parameter": "cover_url",
    "Type": "string",
    "Description": "URL of the cover image"
  },
  {
    "Parameter": "content_url",
    "Type": "string",
    "Description": "URL of the content"
  },
  {
    "Parameter": "source_url",
    "Type": "string",
    "Description": "URL of the source article. If left empty, there is no entry to view the original article."
  }
]
```

## 4. Notes

No special notes for this API

## 5. Code Example

Request Example

``` json
{}
```

Response Example

``` json
{ 
   "is_add_friend_reply_open": 1, 
   "is_autoreply_open": 1, 
   "add_friend_autoreply_info": { 
       "type": "text", 
       "content": "Thanks for your attention!"
   }, 
   "message_default_autoreply_info": { 
       "type": "text", 
       "content": "Hello, this is autoreply!"
   }, 
   "keyword_autoreply_info": { 
       "list": [ 
           { 
               "rule_name": "autoreply-news", 
               "create_time": 1423028166, 
               "reply_mode": "reply_all", 
               "keyword_list_info": [ 
                   { 
                       "type": "text", 
                       "match_mode": "contain", 
                       "content": "news_test" // Here content is the keyword content
                   }
               ], 
               "reply_list_info": [ 
                   { 
                       "type": "news", 
                       "news_info": { 
                           "list": [ 
                               { 
                                   "title": "it's news", 
                                   "author": "jim", 
                                   "digest": "it's digest", 
                                   "show_cover": 1,  "cover_url": "http://mmbiz.qpic.cn/mmbiz/GE7et87vE9vicuCibqXsX9GPPLuEtBfXfKbE8sWdt2DDcL0dMfQWJWTVn1N8DxI0gcRmrtqBOuwQH

euPKmFLK0ZQ/0", 
                                   "content_url": "http://mp.weixin.qq.com/s?__biz=MjM5ODUwNTM3Ng==&mid=203929886&idx=1&sn=628f964cf0c6d84c026881b6959aea8b#rd", 
                                   "source_url": "http://www.url.com"
                               }
                           ]
                       }
                   }, 
                   { 
                       "type": "news",
                       "content":"KQb_w_Tiz-nSdVLoTV35Psmty8hGBulGhEdbb9SKs-o", 
                       "news_info": { 
                           "list": [ 
                               { 
                                   "title": "MULTI_NEWS", 
                                   "author": "JIMZHENG", 
                                   "digest": "text", 
                                   "show_cover": 0, 
                                   "cover_url": "http://mmbiz.qpic.cn/mmbiz/GE7et87vE9vicuCibqXsX9GPPLuEtBfXfK0HKuBIa1A1cypS0uY1wickv70iaY1gf3I1DTszuJoS3lAVLv

hTcm9sDA/0", 
                                   "content_url": "http://mp.weixin.qq.com/s?__biz=MjM5ODUwNTM3Ng==&mid=204013432&idx=1&sn=80ce6d9abcb832237bf86c87e50fda15#rd", 
                                   "source_url": ""
                               },
                               { 
                                   "title": "MULTI_NEWS4", 
                                   "author": "JIMZHENG", 
                                   "digest": "MULTI_NEWSMULTI_NEWSMULTI_NEWSMULTI_NEWSMULTI_NEWSMULT", 
                                   "show_cover": 1, 
                                   "cover_url": "http://mmbiz.qpic.cn/mmbiz/GE7et87vE9vicuCibqXsX9GPPLuEtBfXfKbE8sWdt2DDcL0dMfQWJWTVn1N8DxI0gcRmrtqBOuwQ

HeuPKmFLK0ZQ/0", 
                                   "content_url": "http://mp.weixin.qq.com/s?__biz=MjM5ODUwNTM3Ng==&mid=204013432&idx=5&sn=b4ef73a915e7c2265e437096582774af#rd", 
                                   "source_url": ""
                               }
                           ]
                       }
                   }
               ]
           }, 
           { 
               "rule_name": "autoreply-voice", 
               "create_time": 1423027971, 
               "reply_mode": "random_one", 
               "keyword_list_info": [ 
                   { 
                       "type": "text", 
                       "match_mode": "contain", 
                       "content": "voice test"
                   }
               ], 
               "reply_list_info": [ 
                   { 
                       "type": "voice", 
                       "content": "NESsxgHEvAcg3egJTtYj4uG1PTL6iPhratdWKDLAXYErhN6oEEfMdVyblWtBY5vp"
                   }
               ]
           }, 
           { 
               "rule_name": "autoreply-text", 
               "create_time": 1423027926, 
               "reply_mode": "random_one", 
               "keyword_list_info": [ 
                   { 
                       "type": "text", 
                       "match_mode": "contain", 
                       "content": "text test"
                   }
               ], 
               "reply_list_info": [ 
                   { 
                       "type": "text", 
                       "content": "hello!text!"
                   }
               ]
           }, 
           { 
               "rule_name": "autoreply-video", 
               "create_time": 1423027801, 
               "reply_mode": "random_one", 
               "keyword_list_info": [ 
                   { 
                       "type": "text", 
                       "match_mode": "equal", 
                       "content": "video test"
                   }
               ],

"reply_list_info": [ 
                   { 
                 "type": "video", 
"content": "http://61.182.133.153/vweixinp.tc.qq.com/1007_114bcede9a2244eeb5ab7f76d951df5f.f10.mp4?vkey=7183E5C952B16C3AB1991BA8138673DE1037CB82A29801A504B64A77F691BF9DF7AD054A9B7FE683&sha=0&save=1"
                   }
               ]
           }
       ]
   }
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "0",
    "Error Description": "ok or in a normal state",
    "Solution": "ok refers to the transition from an abnormal state to a normal state, while in a normal state indicates that it was already in a normal state"
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Official Account": "✔",
    "Service Account": "✔"
  }
]
```

- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
