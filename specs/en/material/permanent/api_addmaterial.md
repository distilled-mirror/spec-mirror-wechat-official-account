# Upload Permanent Media

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: addMaterial

This API is used to add permanent media materials such as images, audio, and videos.

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/material/add_material?access_token=ACCESS_TOKEN&type=video
```

### Cloud Call

- Call Method: officialAccount.material.addMaterial

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 11, 100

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
  },
  {
    "Parameter": "type",
    "Type": "string",
    "Required": "Yes",
    "Example": "video",
    "Description": "Media type: image (image), audio (voice), video (video), and thumbnail (thumb)"
  }
]
```

### Request Body `Request Payload`

```json
[
  {
    "Parameter": "media",
    "Type": "formdata",
    "Required": "Yes",
    "Description": "Media file identifier"
  },
  {
    "Parameter": "description",
    "Type": "object",
    "Required": "No",
    "Description": "Media description information; required when uploading video materials"
  }
]
```

### Body.description `Object Payload`

Media description information; required when uploading video materials

```json
[
  {
    "Parameter": "title",
    "Type": "string",
    "Required": "No",
    "Example": "Video title",
    "Description": "Video material description title"
  },
  {
    "Parameter": "introduction",
    "Type": "string",
    "Required": "No",
    "Example": "Video summary",
    "Description": "Video material description summary"
  }
]
```

## 3. Response Parameters

### Response Body `Response Payload`

```json
[
  {
    "Parameter": "media_id",
    "Type": "string",
    "Description": "media_id of the newly added permanent material"
  },
  {
    "Parameter": "url",
    "Type": "string",
    "Description": "Image material URL (returned only for images)"
  }
]
```

## 4. Notes

1. After a permanent image material is added, a URL is returned to the developer. Developers can use it within Tencent-affiliated domains (images will be blocked if used outside of Tencent-affiliated domains).
2. The total number of materials stored in the Official Account's library is limited: the limit is 100,000 for graphic and image materials, and 1,000 for other types.
3. Requirements for material formats and sizes are consistent with the Official Account Platform website:
 - Image (image): 10M, supports bmp/png/jpeg/jpg/gif formats
 - Audio (voice): 2M, playback length must not exceed 60s, supports mp3/wma/wav/amr formats
 - Video (video): 10MB, supports MP4 format
 - Thumbnail (thumb): 64KB, supports JPG format
4. In the specific content of graphic messages, the WeChat backend will filter external image links. Image URLs must be obtained by uploading images via the [Upload Graphic Message Image](api_uploadimage) API.
5. Images uploaded via the [Upload Graphic Message Image](api_uploadimage) API do not count towards the 100,000 image limit in the Official Account's material library. Images only support jpg/png formats, and their size must be less than 1MB.
6. Graphic messages support inserting links to articles that have been mass-sent by your own account or other Official Accounts/Service Accounts in the body text.

## 5. Code Example

### 5.1 Example of adding a video

Request Example

``` bash
curl "https://api.weixin.qq.com/cgi-bin/material/add_material?access_token=ACCESS_TOKEN&type=TYPE" -F media=@media.file -F description='{"title":VIDEO_TITLE, "introduction":INTRODUCTION}'
```

Response Example

``` json
{
  "media_id": "MEDIA_ID_123456",
  "url": ""
}
```

### 5.2 Example of adding an image

Request Example

``` json
curl "https://api.weixin.qq.com/cgi-bin/material/add_material?access_token=ACCESS_TOKEN&type=TYPE" -F media=@media.file
```

Response Example

``` json
{
  "media_id": "MEDIA_ID_654321",
  "url": "https://example.com/image.jpg"
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "40007",
    "Error Description": "invalid media_id",
    "Solution": "Invalid media ID"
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
