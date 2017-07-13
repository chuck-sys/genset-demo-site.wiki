Gets the log file for a specific session.

#### URL

`/api/uploads/<sid>/logs`

#### Method

`GET`

#### URL Parameters

None

#### Data Parameters

None

#### Responses

Code | Reason
---|---
200 | Successful getting said log file
404 | Log file not found
403 | An attempt at gaining access to the filesystem is made

#### Sample Call

```js
$.get("/api/uploads/_432nevsr3/logs", function(resp) {
    $("#logs").text(resp);
});
```