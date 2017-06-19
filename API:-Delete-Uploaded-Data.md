Deletes uploaded data, safely.

#### URL

`/api/upload/<sid>`

#### Method

`DELETE`

#### URL Parameters

None

#### Data Parameters

None

#### Responses

Code | Reason
---|---
200 | Successful deleting data
400 | Invalid `sid` session ID
403 | Session folder not found

#### Sample Call

```html
<a href="/api/upload/123456"
```