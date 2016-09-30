**Lists active transfers.**

```javascript
putioClient.transfers.getTransfersList().then((result) => console.log(JSON.parse(result)));
```

```json
{
  "status": "OK",
  "transfers": [
    {
      "availability": null,
      "callback_url": null,
      "client_ip": null,
      "created_at": "2016-09-10T23:41:28",
      "created_torrent": false,
      "current_ratio": 0,
      "down_speed": 0,
      "download_id": 21544422,
      "downloaded": 0,
      "error_message": null,
      "estimated_time": null,
      "extract": false,
      "file_id": 423955700,
      "finished_at": "2016-09-10T23:41:30",
      "id": 36738408,
      "is_private": false,
      "links": [],
      "name": "Old video",
      "peers_connected": 0,
      "peers_getting_from_us": 0,
      "peers_sending_to_us": 0,
      "percent_done": 100,
      "save_parent_id": 419011983,
      "seconds_seeding": 0,
      "simulated": true,
      "size": 185776322,
      "source": "magnet:?xt=urn:btih:194a4c341487fd12d36718054c1e8fef4358b2ab3",
      "status": "COMPLETED",
      "status_message": "Completed 3 hours ago.",
      "subscription_id": null,
      "torrent_link": "/v2/transfers/36738408/torrent",
      "tracker_message": null,
      "type": "TORRENT",
      "up_speed": 0,
      "uploaded": 0
    },
    {
      "availability": null,
      "callback_url": null,
      "client_ip": null,
      "created_at": "2016-09-11T00:41:06",
      "created_torrent": false,
      "current_ratio": 0,
      "down_speed": 0,
      "download_id": 21426777,
      "downloaded": 0,
      "error_message": null,
      "estimated_time": null,
      "extract": false,
      "file_id": 423959369,
      "finished_at": "2016-09-11T00:41:07",
      "id": 36738987,
      "is_private": false,
      "links": [],
      "name": "New TV show",
      "peers_connected": 0,
      "peers_getting_from_us": 0,
      "peers_sending_to_us": 0,
      "percent_done": 100,
      "save_parent_id": 216935567,
      "seconds_seeding": 0,
      "simulated": true,
      "size": 997190543,
      "source": "magnet:?xt=urn:btih:194a4c341487fd12d36718054c1e8fef4358b2ab3",
      "status": "COMPLETED",
      "status_message": "Completed 2 hours ago.",
      "subscription_id": null,
      "torrent_link": "/v2/transfers/36738987/torrent",
      "tracker_message": null,
      "type": "TORRENT",
      "up_speed": 0,
      "uploaded": 0
    }
  ]
}
```

**Adds a new transfer.**

```javascript
const urlToDownload = [];
urlToDownload.push('{"url":"magnet:?xt=ahbytwohq0,”email_when_complete":false,"save_parent_id":0}');

putioClient.transfers.addTransfer(urlToDownload).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "errors": [],
  "status": "OK",
  "transfers": [
    {
      "transfer": {
        "availability": null,
        "callback_url": null,
        "client_ip": null,
        "created_at": "2016-09-11T04:05:48",
        "created_torrent": false,
        "current_ratio": "0.00",
        "down_speed": 0,
        "download_id": null,
        "downloaded": 0,
        "error_message": null,
        "estimated_time": null,
        "extract": false,
        "file_id": null,
        "finished_at": null,
        "id": 36740793,
        "is_private": false,
        "name": "A video",
        "peers_connected": 0,
        "peers_getting_from_us": 0,
        "peers_sending_to_us": 0,
        "percent_done": 0,
        "save_parent_id": 0,
        "seconds_seeding": 0,
        "simulated": false,
        "size": 0,
        "source": "magnet:?xt=urn:btih:194a4c341487fd12d36718054c1e8fef4358b2ab3",
        "status": "IN_QUEUE",
        "status_message": "In queue...",
        "subscription_id": null,
        "torrent_link": "/v2/transfers/36740793/torrent",
        "tracker_message": null,
        "type": "TORRENT",
        "up_speed": 0,
        "uploaded": 0
      }
    }
  ]
}
```

**Returns a transfer’s properties.**

```javascript
const transferId = 36738408;
putioClient.transfers.getTransferId(transferId).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "status": "OK",
  "transfer": {
    "availability": null,
    "callback_url": null,
    "client_ip": null,
    "created_at": "2016-09-10T23:41:28",
    "created_torrent": false,
    "current_ratio": 0,
    "down_speed": 0,
    "download_id": 21544422,
    "downloaded": 0,
    "error_message": null,
    "estimated_time": null,
    "extract": false,
    "file_id": 423955700,
    "finished_at": "2016-09-10T23:41:30",
    "id": 36738408,
    "is_private": false,
    "name": "A new video",
    "peers_connected": 0,
    "peers_getting_from_us": 0,
    "peers_sending_to_us": 0,
    "percent_done": 100,
    "save_parent_id": 419011983,
    "seconds_seeding": 0,
    "simulated": true,
    "size": 185776322,
    "source": "magnet:?xt=urn:btih:194a4c341487fd12d36718054c1e8fef4358b2ab3",
    "status": "COMPLETED",
    "status_message": "Completed 3 hours ago.",
    "subscription_id": null,
    "torrent_link": "/v2/transfers/36738408/torrent",
    "tracker_message": null,
    "type": "TORRENT",
    "up_speed": 0,
    "uploaded": 0
  }
}
```

**Get information on transfer**

```javascript
const urlToDownload = 'magnet:?xt=ahbytwohq0';
putioClient.transfers.getTransferInfo(urlToDownload).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "disk_avail": 54285948875,
  "ret": [
    {
      "dltype": 1,
      "file_size": 0,
      "human_size": "unknown",
      "name": "A video",
      "type_name": "folder",
      "url": "magnet:?xt=urn:btih:194a4c341487fd12d36718054c1e8fef4358b2ab3"
    }
  ],
  "status": "OK"
}
```

**Retry previously failed transfer.**

```javascript
const transferId = 36738408;
putioClient.transfers.retryTransfer(transferId).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "status": "OK",
  "transfer": {
    "availability": 0,
    "callback_url": null,
    "client_ip": null,
    "created_at": "2016-09-11T03:36:42",
    "created_torrent": false,
    "current_ratio": "-1.00",
    "down_speed": 0,
    "download_id": 21565127,
    "downloaded": 0,
    "error_message": null,
    "estimated_time": -1,
    "extract": false,
    "file_id": null,
    "finished_at": null,
    "id": 36740589,
    "is_private": false,
    "name": "A video",
    "peers_connected": 0,
    "peers_getting_from_us": 0,
    "peers_sending_to_us": 0,
    "percent_done": 0,
    "save_parent_id": 412942848,
    "seconds_seeding": 0,
    "simulated": false,
    "size": 0,
    "source": "magnet:?xt=urn:btih:194a4c341487fd12d36718054c1e8fef4358b2ab3",
    "status": "IN_QUEUE",
    "status_message": "In queue...",
    "subscription_id": null,
    "torrent_link": "/v2/transfers/36740589/torrent",
    "tracker_message": null,
    "type": "TORRENT",
    "up_speed": 0,
    "uploaded": 0
  }
}
```

**Deletes the given transfers.**

```javascript
const transferId = [36738408];
putioClient.transfers.cancelTransfers(transferId).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "status": "OK"
}
```

**Clean completed transfers from the list.**

```javascript
putioClient.transfers.cleanTransfers().then((result) => console.log(JSON.parse(result)));
```

```json
{
  "status": "OK"
}
```