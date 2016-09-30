Welcome to the put.io-node wiki!
================================

This is a NPM module for [put.io API v2](https://api.put.io/v2/docs/). 
It supports all the methods & functions that put.io's API provides: Files, Transfers, Zips, Friends, Account, Events, and it's very easy to use.

If there's something you don't like, something that doesn't work, or something you simply think that can be improved, [send me a pull request](https://github.com/alormil/put.io-node/compare).

**Here are some examples:**

``` javascript
const Client = require('put.io-node').Client;

// Initialize client with your own app token
const apiClient = new Client('XYZTOKEN');

// Account
// Retrieve Account Info
apiClient.account.getAccountInfo().then((result) => console.log(JSON.parse(result))); 

// Friends
// Send Friend Request
apiClient.friends.sendFriendRequest('Bob').then((result) => console.log(JSON.parse(result)));

// Zips
// Create Zip from File list
apiClient.zips.createZip([123,556,989]).then((result) => console.log(JSON.parse(result)));

// Transfers
// Get List of Transfers
apiClient.transfers.getTransfersList().then((result) => console.log(JSON.parse(result)));

// Files
// Create Folder
apiClient.files.createFolder('Folder123', 0).then((result) => console.log(JSON.parse(result)));

// Events
// Get List of Events
apiClient.events.getEventsList().then((result) => console.log(JSON.parse(result)));
```


