# Add Temporary Media

[Debug Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_tools)

> This API should be called on the server side and cannot be called directly on the client side (Mini Program, web page, APP, etc.). For details, please refer to [API Call Guide](/doc/oplatform/developers/dev/guide.en.md).

API English Name: uploadTempMedia

This interface is used to upload temporary multimedia files

## 1. Call Method

### HTTPS Call

```bash
POST https://api.weixin.qq.com/cgi-bin/media/upload?access_token=ACCESS_TOKEN&type=TYPE
```

### Cloud Call

- Call Method: officialAccount.media.upload

- Input and output parameters are the same as HTTPS call. For call method, please refer to [Cloud Call](/doc/oplatform/developers/dev/cloudCall.en.md) documentation.

### Third-party Call

- This API supports third-party platforms on behalf of Merchant call.

- The permission set ID of this API is: 1, 3, 8-9, 11, 19, 30-31, 100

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
  },
  {
    "Parameter": "type",
    "Type": "string",
    "Required": "Yes",
    "Description": "Media file type: image, voice, video, or thumb"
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
    "Description": "Media file identifier in form-data, including information such as filename, filelength, and content-type"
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
    "Description": "Media file type"
  },
  {
    "Parameter": "media_id",
    "Type": "string",
    "Description": "Media file identifier"
  },
  {
    "Parameter": "created_at",
    "Type": "number",
    "Description": "Upload timestamp"
  }
]
```

## 4. Notes

1. File size limit: 2MB for images / 10MB for videos
2. Media files are retained for 3 days

#### Additional Information

1. The media_id of temporary media is reusable.

2. **Media files are retained on the WeChat backend for 3 days, meaning the media_id expires after 3 days.**

3. The format and size limits for uploading temporary media are consistent with the Official Accounts Platform website.

4. Image: 10M, supports PNG\JPEG\JPG\GIF formats

5. Voice: 2M, playback duration not exceeding 60s, supports AMR\MP3 formats

6. Video: 10MB, supports MP4 format

7. Thumbnail: 64KB, supports JPG format

## 5. Code Example

Request Example

``` bash
curl -F media=@test.jpg "https://api.weixin.qq.com/cgi-bin/media/upload?access_token=ACCESS_TOKEN&type=TYPE"
```

Response Example

``` json
{
  "errcode": 0,
  "errmsg": "ok",
  "type": "image",
  "media_id": "MEDIA_ID",
  "created_at": 1672500000
}
```

## 6. Error Codes

The following is the error code list of this API, other error codes can refer to [Common Error Codes](/doc/oplatform/developers/errCode/README.md); When encountering errors in calling the API, you can use the official [API Diagnostic Tool](https://developers.weixin.qq.com/console/devtools/debug?utm_source=api_errcode) to assist in locating and analyzing problems.

```json
[
  {
    "Error Code": "-1",
    "Error Description": "system error",
    "Solution": "System is busy. Please have the developer try again later"
  },
  {
    "Error Code": "40001",
    "Error Description": "invalid credential  access_token isinvalid or not latest",
    "Solution": "Incorrect AppSecret when obtaining access_token, or invalid access_token. Please have the developer carefully verify the correctness of the AppSecret, or check if the interface is being called for the correct Official Account"
  },
  {
    "Error Code": "40004",
    "Error Description": "invalid media type",
    "Solution": "Invalid media file type"
  }
]
```

## 7. Applicable Scope

API callable status for different account types:

```json
[
  {
    "Mini Program": "✔",
    "Official Account": "✔",
    "Service Account": "✔",
    "Mini Game": "✔"
  }
]
```

- ✔：This account type can call this API。
- Other account types not explicitly declared cannot call this API unless otherwise specified.
