**Get information about user account.**

```javascript
putioClient.account.getAccountInfo().then((result) => console.log(JSON.parse(result)));
```

```json
{
  "info": {
    "account_active": true,
    "avatar_url": "https://secure.gravatar.com/avatar/660cddd01a41c3f4abad409053209dfa.jpg?s=50",
    "days_until_files_deletion": 0,
    "default_subtitle_language": "eng",
    "disk": {
      "avail": 20849243836,
      "size": 32837847364,
      "used": 53687091200
    },
    "has_voucher": 0,
    "mail": "cenk@gmail.com",
    "passive_account": false,
    "plan_expiration_date": "2014-03-04T06:33:30",
    "settings": {
      "callback_url": "",
      "default_download_folder": 0,
      "default_subtitle_language": "eng",
      "download_folder_unset": false,
      "extraction_default": false,
      "is_invisible": true,
      "nextepisode": true,
      "private_download_host_ip": null,
      "pushover_token": "",
      "routing": "Beauharnois",
      "sorting": "NAME_ASC",
      "start_from": true,
      "subtitle_languages": [
        "eng"
      ],
      "trSorting": "DATEADDED_DESC",
      "use_soon": true
    },
    "simultaneous_download_limit": 10,
    "subtitle_languages": [
      "eng"
    ],
    "user_id": 885962,
    "username": "cenk"
  },
  "status": "OK"
}
```

**Get user preferences.**

```javascript
putioClient.account.getAccountSettings().then((result) => console.log(JSON.parse(result)));
```

```json
{
  "settings": {
    "callback_url": "",
    "default_download_folder": 0,
    "default_subtitle_language": "eng",
    "download_folder_unset": false,
    "extraction_default": false,
    "is_invisible": true,
    "nextepisode": true,
    "private_download_host_ip": null,
    "pushover_token": "",
    "routing": "Beauharnois",
    "sorting": "NAME_ASC",
    "start_from": true,
    "subtitle_languages": [
      "eng"
    ],
    "trSorting": "DATEADDED_DESC",
    "use_soon": true
  },
  "status": "OK"
}
```

**Update user preferences. Only sent parameters are updated.**

```javascript
const settingChanges = {
    is_invisible : false,
    nextepisode : false
};

putioClient.account.setAccountSettings(JSON.stringify(settingChanges)).then((result) => console.log(JSON.parse(result)));
```

```json
{
  "new_login_token": "g7a88uXK265qToFeqtkV",
  "password_reset": false,
  "private_download_host_ip": null,
  "response": "settings_updated",
  "status": "OK"
}
```

