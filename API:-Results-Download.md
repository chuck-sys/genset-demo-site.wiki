Handles results download requests.

#### URL

`/api/download/<sid>`

#### Method

`GET`

#### URL Parameters

None

#### Data Parameters

None

#### Responses

Code | Reason
---|---
200 | Successful getting the results archive
400 | Invalid `sid` session ID
404 | Results archive not found

#### Sample Call

```html
<a href="/api/download/_90rsatars87" class="btn btn-primary">Download Results</a>
```