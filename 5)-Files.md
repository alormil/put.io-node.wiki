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

**Starts the conversion of the given file to mp4.**

```javascript
const fileId = 1234;
putioClient.files.convertToMP4(fileId).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "status": "OK"
}
```

**Returns the status of mp4 conversion of the given file.**

```javascript
const fileId = 1234;
putioClient.files.getMP4Status(fileId).then((result) => console.log(JSON.parse(result)));
```

```json
{
    "status": "OK",
    "mp4": {
     "status": "COMPLETED",
     "percent_done": 100,
     "size": 992242885
    }
}
```

**Sends the contents of the file.**

```javascript
const fileId = 1234;
// In this function depending on the type of file you are downloading, you may want to perform another action
putioClient.files.downloadFile(fileId).then((result) => console.log(result));

```

```text
Lorem Ipsum text file content
```

**Shares given files with given friends or all friends.**

```javascript
const fileIds = [1, 35, 67];
const friends = ['johndoe', 'janedoe'];

putioClient.files.shareFiles(fileIds, friends).then((result) => console.log(JSON.parse(result)));
```

```json
{
    "status": "OK"
}
```

**Returns list of shared files and share information.**

```javascript
putioClient.files.getSharedFiles().then((result) => console.log(JSON.parse(result)));
```

```json
{
    "shared": [
        {
            "id": 115932951,
            "name": "Breaking.Bad.S05E09.720p.HDTV.x264-IMMERSE [PublicHD]",
            "shared_with": "everyone"
        },
        {
            "id": 115231234,
            "name": "MyVideo.mkv",
            "shared_with": 3
        }
    ],
    "status": "OK"
}
```

**Returns list of users file is shared with. Each result item contains a share id which can be used for unsharing.**

```javascript
const fileId = 1234;
putioClient.files.getUsersFileIsSharedWith(fileId).then((result) => console.log(JSON.parse(result)));
```

```json
{
    "shared-with": [
        {
            "user_name": "John Doe",
            "user_avatar_url": "/avatars/johndoe.png",
            "share_id": 3913572317
        },
        {
            "user_name": "Jane Doe",
            "user_avatar_url": "/avatars/janedoe.png",
            "share_id": 3913572318
        }
    ],
    "status": "OK"
}
```

**Unshares given file from given friends or from everyone.**

```javascript
const shares = ['everyone'];
const fileId = 1234;

putioClient.files.unshareFile(fileId, shares).then((result) => console.log(JSON.parse(result)));
```

```json
{
    "status": "OK"
}
```

**Lists available subtitles for user’s preferred language**

```javascript
const fileId = 1234;
putioClient.files.getFileSubtitles(fileId).then((result) => console.log(JSON.parse(result)));
```

```json
{
    "default": "V7mVadfvq34erarjy9tqj0435hgare",
    "status": "OK",
    "subtitles": [
        {
            "key": "V7mVadfvq34erarjy9tqj0435hgare",
            "language": "English",
            "language_code": "eng",
            "name": "MySubtitle1.srt",
            "source": "folder"
        },
        {
            "key": "V7mVafQ73r9902cjgbdfkvj2094css",
            "language": "English",
            "language_code": "eng",
            "name": "MySubtitle2.srt",
            "source": "mkv"
        },
        {
            "key": "V7mVafQ7LC_B7FKcG3pELfos2URzh8I",
            "language": null,
            "language_code": "eng",
            "name": "MySubtitle3.srt",
            "source": "opensubtitles"
        },
        {
            "key": "V7mVafQ7LC_B7FKcG3pELfos2URzh8IO1kvjZHNY=",
            "language": "English",
            "language_code": "eng",
            "name": "MySubtitle4.srt",
            "source": "opensubtitles"
        }
    ]
}
```

**Sends the contents of the subtitle file.**

```javascript
const fileId = 1234;
const format = 'srt';
const key = 'V7mVadfvq34erarjy9tqj0435hgare';

putioClient.files.downloadSubtitle(fileId, key, format).then((result) => console.log(JSON.parse(result)));
```

```text
1
00:04:15,440 --> 00:04:21,740
'Ben'

2
00:04:21,758 --> 00:04:24,282
Michelle, please don't hang up.

3
00:04:25,140 --> 00:04:27,095
Just talk to me, okay?
```

**Serves a HLS playlist for a video file.**

```javascript
const fileId = 1234;
const subtitleKey = 'all';

putioClient.files.getHLSPlaylist(fileId, subtitleKey).then((result) => console.log(JSON.parse(result)));
```

```text
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=1,CODECS="avc1.64001f",RESOLUTION=1920x800
/v2/files/402199496/hls/fragments.m3u8?token=53f34966f22f11e5ab9802caf19cb513&subtitle=off
```

**Sets default video position for a video file.**

```javascript
const fileId = 1234;
const time = 7641;

putioClient.files.setVideoPosition(fileId, time).then((result) => console.log(JSON.parse(result)));
```

```json
{
    "status": "OK"
}
```

**Delete video position for a video file.**

```javascript
const fileId = 1234;
putioClient.files.deleteVideoPosition(fileId).then((result) => console.log(JSON.parse(result)));
```

```json
{
    "status": "OK"
}
```