**Creates zip file for given files.**

```javascript
const fileId = [36738408];
putioClient.zips.createZip(fileId).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "status": "OK",
  "zip_id": "7645645"
}
```

**Lists active zip files.**

```javascript
putioClient.zips.getZipsList().then((result) => console.log(JSON.parse(result)));
```

```json
  {
    "status": "OK",
    "zips": [
        {
            "created_at": "2013-09-07T21:32:03",
            "id": 6546533
        },
        {
            "created_at": "2013-09-07T21:32:03",
            "id": 7645645

        }
    ]
}
```

**Gives detailed information about then give zip file id.**

```javascript
const zipID = 1477908884;
putioClient.zips.getZipId(zipID).then((result) => console.log(JSON.parse(result)));
```

```json
```