### Attr

**Request**

 Method | Request URI | Description
------- | ----------- | ------------
GET     | /api/xpath/attr | Add property xpath to all tags html

**Params**

No params

**Headers**

Name | Required | Value | Description
---- | -------- | -------- | --------
Content-Type | Required | application/json | Sen data with json
Accept | Optional | text/html | Return to first file html how to specify the type "Accept"

**Body**

```json
{
  "files":[
    [
      "name.html",
      "...",
      "text/html"
    ]
  ]
}
```

**Body data detail**

Index | Required | Description
---- | -------- | -----------
0 | Required | Name of file html
1 | Required | xml
2 | Required | Mimetipe of text data xml

**Response**

HTTP status code | Description
---------------- | -----------
200 | Successful request
400 | An error occurred
500 | Internal Server Error


**Response**

```json
{
  "files":[
    [
      "name.html",
      "...",
      "text/html"
    ]
  ]
}
```

**Response Accept: text/html**
```html
<html>
    ...
<html>
```