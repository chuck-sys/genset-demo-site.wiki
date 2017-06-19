Gets the log file for a specific session.

#### URL

`/api/logs`

#### Method

`GET`

#### URL Parameters

Name | Description | Type | Required?
---|---|---|---
`sid` | Session ID of the log files you request | `string` | Yes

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
$.get("/api/logs?sid=123456", function(resp) {
    $("#logs").text(resp);
});
```