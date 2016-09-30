**Lists files in a folder.**

```javascript
const parentFolderId: number = 123;
putioClient.files.getFilesList(parentFolderId).then((result) => console.log(JSON.parse(result)));
```

```json
  {
    "cursor": null,
    "files": [
        {
            "content_type": "application/x-directory",
            "crc32": null,
            "created_at": "2014-08-12T03:57:56",
            "extension": null,
            "file_type": "FOLDER",
            "first_accessed_at": null,
            "folder_type": "REGULAR",
            "icon": "https://api.put.io/images/file_types/folder.png",
            "id": 216935567,
            "is_hidden": false,
            "is_mp4_available": false,
            "is_shared": false,
            "name": "Movies",
            "opensubtitles_hash": null,
            "parent_id": 0,
            "screenshot": null,
            "size": 14423889547
        },       
        {
            "content_type": "text/plain",
            "crc32": "b095e5e3",
            "created_at": "2016-09-18T21:30:18",
            "extension": "",
            "file_type": "TEXT",
            "first_accessed_at": null,
            "folder_type": "REGULAR",
            "icon": "https://api.put.io/images/file_types/text.png",
            "id": 425143313,
            "is_hidden": false,
            "is_mp4_available": false,
            "is_shared": false,
            "name": "test.txt",
            "opensubtitles_hash": null,
            "parent_id": 0,
            "screenshot": null,
            "size": 12
        },
        {
            "content_type": "video/x-matroska",
            "crc32": "cb97ba70",
            "created_at": "2013-09-07T21:32:03",
            "extension": "mkv",
            "file_type": "VIDEO",
            "first_accessed_at": "2013-09-07T21:32:13",
            "folder_type": "REGULAR",
            "icon": "https://put.io/thumbnails/aF5rkZVtYV9pV1iWimSOZWJjWWFaXGZdaZBmY2OJY4uJlV5pj5FiXg%3D%3D.jpg",
            "id": 7645645,
            "is_hidden": false,
            "is_mp4_available": false,
            "is_shared": false,
            "name": "MyVideo.mkv",
            "opensubtitles_hash": "acc2785ffa573c69",
            "parent_id": 123,
            "screenshot": "https://put.io/screenshots/aF5rkZVtYV9pV1iWimSOZWJjWWFaXGZdaZBmY2OJY4uJlV5pj5FiXg%3D%3D.jpg",
            "size": 1155197659,
            "start_from": 0
        }
    ],
    "parent": {
            "content_type": "application/x-directory",
            "crc32": null,
            "created_at": "2013-09-25T03:58:34",
            "extension": null,
            "file_type": "FOLDER",
            "first_accessed_at": null,
            "folder_type": "REGULAR",
            "icon": "https://api.put.io/images/file_types/folder.png",
            "id": 0,
            "is_hidden": false,
            "is_mp4_available": null,
            "is_shared": false,
            "name": "Your Files",
            "opensubtitles_hash": null,
            "parent_id": null,
            "screenshot": null,
            "size": 53088233525
    },
    "status": "OK"
}
```

**Searches your (and shared) files. Returns 50 results at a time. The url for next 50 results is given in the “next” paramater.**

```javascript
const query = 'jazz';
const page = 1;

putioClient.files.searchFiles(query, page).then((result) => console.log(JSON.parse(result)));
```

```json
  {
    "files": [
        {
            "content_type": "text/plain",
            "crc32": "b095e5e3",
            "created_at": "2016-09-18T21:30:18",
            "extension": "",
            "file_type": "TEXT",
            "first_accessed_at": null,
            "folder_type": "REGULAR",
            "icon": "https://api.put.io/images/file_types/text.png",
            "id": 425143313,
            "is_hidden": false,
            "is_mp4_available": false,
            "is_shared": false,
            "name": "test.txt",
            "opensubtitles_hash": null,
            "parent_id": 0,
            "screenshot": null,
            "size": 12,
            "sender_name": "xyz"
        },
        {
            "content_type": "video/x-matroska",
            "crc32": "cb97ba70",
            "created_at": "2013-09-07T21:32:03",
            "extension": "mkv",
            "file_type": "VIDEO",
            "first_accessed_at": "2013-09-07T21:32:13",
            "folder_type": "REGULAR",
            "icon": "https://put.io/thumbnails/aF5rkZVtYV9pV1iWimSOZWJjWWFaXGZdaZBmY2OJY4uJlV5pj5FiXg%3D%3D.jpg",
            "id": 7645645,
            "is_hidden": false,
            "is_mp4_available": false,
            "is_shared": false,
            "name": "MyVideo.mkv",
            "opensubtitles_hash": "acc2785ffa573c69",
            "parent_id": 123,
            "screenshot": "https://put.io/screenshots/aF5rkZVtYV9pV1iWimSOZWJjWWFaXGZdaZBmY2OJY4uJlV5pj5FiXg%3D%3D.jpg",
            "size": 1155197659,
            "sender_name": "xyz",
            "start_from": 0
        }

        
    ],
    "status": "OK",
    "next": "http://api.put.io/v2/files/search/YOUR_QUERY/page/2"
}
```

**Uploads a file. If the uploaded file is a torrent file, starts it as a transfer.**

```javascript
const file = `${__filename}`;
// You can also add filename and or parent_id parameter as well
putioClient.files.uploadFile(file).then((result) => console.log(JSON.parse(result)));
```

If not a torrent file.
```json
{
  "status": "OK",
  "file": {
    "is_shared": false,
    "name": "8940995208_5da979c52f.jpg",
    "screenshot": "https://put.io/screenshots/ZFZnX5VpY4qSV4yRWZmPlZNhiGKLh2VdbV5gaGGMZolZlliXkGJhkQ%3D%3D.jpg",
    "first_accessed_at": null,
    "file_type": "IMAGE",
    "created_at": "2016-09-19T02:34:00.799444",
    "folder_type": "REGULAR",
    "opensubtitles_hash": null,
    "parent_id": 0,
    "is_mp4_available": false,
    "extension": "",
    "content_type": "image/jpeg",
    "crc32": "0e4c5319",
    "is_hidden": false,
    "icon": "https://put.io/thumbnails/ZFZnX5VpY4qSV4yRWZmPlZNhiGKLh2VdbV5gaGGMZolZlliXkGJhkQ%3D%3D.jpg",
    "id": 425177319,
    "size": 25124
  }
}
```

If the file is a torrent file, a transfer object is returned

```json
{
    "status": "OK",
    "transfer": {
        "uploaded": 0,
        "estimated_time": null,
        "seconds_seeding": 0,
        "availability": null,
        "peers_getting_from_us": 0,
        "extract": false,
        "current_ratio": "0.00",
        "size": 4088944687,
        "created_torrent": false,
        "up_speed": 0,
        "id": 36843332,
        "source": null,
        "finished_at": null,
        "subscription_id": null,
        "type": "TORRENT",
        "status": "IN_QUEUE",
        "client_ip": null,
        "download_id": null,
        "down_speed": 0,
        "peers_connected": 0,
        "downloaded": 0,
        "file_id": null,
        "peers_sending_to_us": 0,
        "percent_done": 0,
        "is_private": true,
        "tracker_message": null,
        "name": "TedVideo",
        "torrent_link": "/v2/transfers/36843332/torrent",
        "status_message": "In queue...",
        "created_at": "2016-09-18T21:36:23",
        "error_message": null,
        "save_parent_id": 0,
        "simulated": false,
        "callback_url": ""
    }
}
```

**Creates a new folder.**

```javascript
const name = 'test';
const parentID = 0;

putioClient.files.createFolder(name, parentID).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "file": {
    "content_type": "application/x-directory",
    "crc32": null,
    "created_at": "2016-09-19T00:21:41",
    "extension": null,
    "file_type": "FOLDER",
    "first_accessed_at": null,
    "folder_type": "REGULAR",
    "icon": "https://api.put.io/images/file_types/folder.png",
    "id": 425161765,
    "is_hidden": false,
    "is_mp4_available": false,
    "is_shared": false,
    "name": "test",
    "opensubtitles_hash": null,
    "parent_id": 0,
    "screenshot": null,
    "size": 0
  },
  "status": "OK"
}
```

**Returns a file’s properties.**

```javascript
const fileId = 12345;
const parentFolderId = 123;

putioClient.files.getFileId(fileId, parentFolderId).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "file": {
    "content_type": "video/mp4",
    "crc32": "07d104c0",
    "created_at": "2016-08-07T05:51:38",
    "extension": "mp4",
    "file_type": "VIDEO",
    "first_accessed_at": "2016-08-13T17:10:10",
    "folder_type": "REGULAR",
    "icon": "https://api.put.io/thumbnails/jgfjtfttfyfryry%3D%3D.jpg",
    "id": 418895285,
    "is_hidden": false,
    "is_mp4_available": true,
    "is_shared": false,
    "mp4_size": 2427924164,
    "name": "Movie.mp4",
    "opensubtitles_hash": "7e6cde65fdb81499",
    "parent_id": 216935567,
    "screenshot": "https://api.put.io/screenshots/jgfjtfttfyfryry%3D%3D.jpg",
    "size": 872625314,
    "start_from": 0
  },
  "status": "OK"
}
```

**Deletes given files.**

```javascript
const fileIds = [1, 35, 67];
putioClient.files.deleteFiles(fileIds).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "status": "OK"
}
```

**Renames given file.**

```javascript
const fileId = 123;
const filename = 'new_file_name';

putioClient.files.renameFile(fileId, filename).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "status": "OK"
}
```

**Moves files to the given destination.**

```javascript
const fileIds = [1, 35, 67];
const parentFolderId = 123;

putioClient.files.moveFiles(fileIds, parentFolderId).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "status": "OK"
}
```

