Deletes uploaded data, safely. Also removes the corresponding firebase entry, if any.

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

```js
$.ajax({
    url: "/api/upload/123456",
    type: "DELETE"
})
.done(function(resp) {
    window.location.href = "/";
}
```

#### Note

Will not delete the data in testing mode; only deletes user upload data when
`TESTING == False`.