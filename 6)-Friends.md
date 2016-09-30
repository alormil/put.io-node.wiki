**Lists friends.**

```javascript
putioClient.friends.getFriendsList().then((result) => console.log(JSON.parse(result)));
```

```json
{
    "friends": [
        {
            "name": "foo"
        },
        {
            "name": "bar"
        }
    ],
    "status": "OK",
    "total": 0
}
```

**Search users**

```javascript
const testName = 'testUserName';
putioClient.friends.searchUsers(testName).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "status": "OK",
  "users": [
    {
      "avatar_url": "https://secure.gravatar.com/avatar/A5TlBKQF193UVwbBSrDz22u9uBq68etv.jpg?s=50",
      "id": 775533,
      "invited": true,
      "name": "tedoutb"
    }
  ]
}
```

**Lists incoming friend requests.**

```javascript
const testName = 'testUserName';
putioClient.friends.searchUsers(testName).then((result) => console.log(JSON.parse(result)));
```

```json
{
    "friends": [
        {
        "name": "foo"
        },
        {
         "name": "bar"
        }
    ],
     "status": "OK"
}
```

**Sends a friend request to the given username.**

```javascript
const testName = 'testUserName';
putioClient.friends.sendFriendRequest(testName).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "status": "OK"
}
```

**Approves a friend request from the given username.**

```javascript
const testName = 'testUserName';
putioClient.friends.approveFriendRequest(testName).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "status": "OK"
}
```

**Denies a friend request from the given username.**

```javascript
const testName = 'testUserName';
putioClient.friends.denyFriendRequest(testName).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "status": "OK"
}
```

**Removes friend from friend list.**

```javascript
const testName = 'testUserName';
putioClient.friends.unfriend(testName).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "status": "OK"
}
```

