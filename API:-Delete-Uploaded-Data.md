Deletes uploaded data, safely. Also removes the corresponding firebase entry, if any.

#### URL

`/api/uploads/<sid>`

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
    url: "/api/uploads/_432nevsr3",
    type: "DELETE"
})
.done(function(resp) {
    window.location.href = "/";
});
```

#### Note

Will not delete the data in testing mode; only deletes user upload data when
`TESTING == False`. Will still delete firebase data if firebase is available
(`FIREBASE == True`).

When you delete the data in testing mode, you won't be able to access it in the
front end because the session ID is removed from the temporary file list. Since
the only way to view an upload is to have it whitelisted (exists) on the temporary
file list, removing it from the list is as effective as deleting it, minus the fact
that it takes up space. To have it auto-magically re-inserted into the whitelist,
the only option is to restart the server.

When the server restarts, the uploads folder is checked to see if any uploads exist;
the session IDs of the uploads are added to whitelist, and the server starts up.