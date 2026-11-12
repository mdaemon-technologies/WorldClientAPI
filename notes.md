[Home](README.md) | [Authenticate](authenticate.md) | [Settings](settings.md) | [Folders](folders.md) | [Compose](compose.md) | [Messages](messages.md) | [Contacts](contacts.md) | [Events](events.md) | [Tasks](tasks.md) | [Notes](notes.md) | [Documents](documents.md) | [RTC](rtc.md) | [Categories](categories.md) | [Reminders](reminders.md) | [Recorder](recorder.md) | [FreeBusy](freebusy.md) | [Cloud Storage](cloud-storage.md) | [Conversations](conversations.md) | [Ping](ping.md)

---

# Notes

## Requests

### GET
- [Single Note](#single-note)
- [All Notes](#all-notes)
- [Sort Notes](#sort-notes)
- [Search Notes](#search-notes)
- [Download Attachment](#download-attachment)

### POST
- [Upload Attachment](#upload-attachment)
- [Move](#move)
- [Copy](#copy)
- [Attach Message Attachments to a New Note](#attach-message-attachments-to-a-new-note)

### PUT
- [Create Note](#create-note)
- [Update Note](#update-note)

### DELETE
- [Delete Note](#delete-note)
- [Delete Attachment](#delete-attachment)

---

## Required URI Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| route | string | `notes` |
| folder | number | folder_id |

---

## GET

### Single Note

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | note_id |

**Responses**

*success*

```json
{
    "id": number,
    "body": string, // text/plain formatted string
    "body_html": string, // text/HTML formatted string
    "color": number, // 0 = Blue, 1 = Green, 2 = Pink, 3 = Yellow, 4 = White
    "categories": string, // comma delimited list
    "contacts": string, // comma delimited list of contacts
    "created_by": string, // email address of creator
    "created": string, // ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm
    "modified": string, // ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm
    "top": number,
    "left": number,
    "height": number,
    "width": number,
    "attachments": [
        {
            "name": string,
            "mime_type": string,
            "size": number, // bytes
            "id": number // position among the note's files, starting at 1; renumbered after a delete, and may have gaps
        }
    ],
    "permissions": { // the user's rights in the note's folder, not per note; can_edit means write and delete
        "can_create": boolean,
        "can_insert": boolean,
        "can_delete": boolean,
        "can_edit": boolean,
        "can_read": boolean,
        "can_write": boolean
    }
}
```

*failure*

```json
{
    "error": string // error_message
}
```

**Example Request**

```
GET /WorldClientAPI?session={session_id}&route=notes&folder={folder_id}&id={note_id}
```

or

```
GET /WorldClientAPI/notes/{folder_id}/note/{note_id}?session={session_id}
```

---

### All Notes

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| page | number | Page number |
| max_per_page | number | Optional - default setting exists |

**Responses**

*success*

```json
{
    "notes": [ ],
    "permissions": {
        "can_read": boolean,
        "can_create": boolean,
        "can_edit": boolean,
        "can_write": boolean,
        "can_delete": boolean
    },
    "sort_column": string,
    "sort_ascending": boolean,
    "page": number, // current page
    "pages": number, // total pages
    "total": number // total number of notes
}
```

`notes` is filled with note objects like above minus the following properties:

- attachments
- contacts

plus the following properties:

| Property | Type | Description |
|----------|------|-------------|
| has_attachments | boolean | Whether the note has attachments |

*failure*

```json
{
    "error": string // error_message
}
```

**Example Request**

```
GET /WorldClientAPI?session={session_id}&route=notes&folder={folder_id}&page={page_number}
```

or

```
GET /WorldClientAPI/notes/{folder_id}/page/{page_number}?session={session_id}
```

---

### Sort Notes

To change the sort order and sort column, include these parameters with any GET request for multiple notes.

`sort_column` options: `"body"`, `"created"`, `"modified"`, `"color"`, `"categories"`

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| sort_column | string | Column to sort by |
| sort_ascending | boolean | Sort direction |
| page | number | Page number |

**Responses**

*success*

```json
{
    "notes": [ ] // filled with note objects like the All Notes GET
}
```

*failure*

```json
{
    "error": "InvalidParameter",
    "parameter": "sort_column"
}
```

**Example Request**

```
GET /WorldClientAPI?session={session_id}&route=notes&folder={folder_id}&page={page_number}&sort_column={sort_column}&sort_ascending={boolean}
```

or

```
GET /WorldClientAPI/notes/{folder_id}/page/{page_number}?session={session_id}&sort_column={sort_column}&sort_ascending={boolean}
```

---

### Search Notes

The search value searches on the following properties:

- body
- categories

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| search | string | Search term |
| page | number | Page number |

**Responses**

*success*

```json
{
    "notes": [ ] // filled with note objects like the All Notes GET
}
```

*failure*

```json
{
    "error": "InvalidParameter",
    "parameter": "search"
}
```

**Example Request**

```
GET /WorldClientAPI?session={session_id}&route=notes&folder={folder_id}&page={page_number}&search={string}
```

or

```
GET /WorldClientAPI/notes/{folder_id}/page/{page_number}?session={session_id}&search={string}
```

---

### Download Attachment

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | note_id |
| attachment | number | attachment_id |

or

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | note_id |
| download | number | attachment_id (deprecated) |

**Responses**

*success*

Download begins.

*failure*

The folder is checked first, and a failure there comes back as JSON before any download starts: `{"error": "InvalidParameter", "parameter": "folder"}` when the folder does not exist or is not a notes folder, or `{"error": "InadequatePermissions"}` without `can_read`. Without `id` the request is not a download: it is answered as [All Notes](#all-notes). Otherwise:

- `401 Unauthorized`
- `404 Not Found`
- `500 Internal Server Error`

**Example Request**

```
GET /WorldClientAPI?session={session_id}&route=notes&folder={folder_id}&id={note_id}&attachment={attachment_id}
```

or

```
GET /WorldClientAPI/notes/{folder_id}/note/{note_id}/attachment/{attachment_id}?session={session_id}
```

---

## POST

### Upload Attachment

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | note_id (for saved notes) |
| new | number | 1 (for unsaved notes) |
| attachment | number | 1 |

or

| Parameter | Type | Description |
|-----------|------|-------------|
| upload | number | 1 (deprecated) |

**Responses**

*success (existing note)*

The files are added to the note at once, and the reply is the note's whole attachment list:

```json
[
    {
        "name": string,
        "mime_type": string,
        "size": number, // bytes
        "id": number // position, as in Single Note
    }
]
```

*success (new note - unsaved)*

```json
[
    {
        "mime_type": string,
        "name": string,
        "size": number, // bytes
        "temp": string // temporary file name on the server; it can be used once
    }
]
```

When the note is sent to the server, the attachments will be added to the note.

One request can carry several files. A saved note needs `can_edit` on the folder (write and delete); a new note needs `can_insert`.

*failure*

```json
{
    "error": string // error_message
}
```

`error` is a message in the user's language when the user lacks the right, or a file is larger than the size limit, has a blocked type or is refused by the virus scan. Otherwise it is `InternalError` (for example, a file with no name, or a note that cannot be read or saved). The first refused file fails the whole request: nothing is added to a saved note, and for a new note the files before it are not returned.

A request with no file part returns `{}` for a new note, and `InternalError` for a saved note.

**Example Request**

Known Note:

```
POST /WorldClientAPI?session={session_id}&route=notes&folder={folder_id}&id={note_id}&attachment=1
```

or

```
POST /WorldClientAPI/notes/{folder_id}/note/{note_id}/attachment?session={session_id}
```

New Note:

```
POST /WorldClientAPI?session={session_id}&route=notes&folder={folder_id}&new=1&attachment=1
```

or

```
POST /WorldClientAPI/notes/{folder_id}/new/attachment?session={session_id}
```

---

### Move

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | note_id |
| move | number | folder_id to move to |

**Responses**

*success*

```json
{
    "success": true
}
```

*failure*

```json
{
    "error": "InvalidParameter",
    "parameter": "move"
}
```

**Example Request**

```
POST /WorldClientAPI?session={session_id}&route=notes&folder={folder_id}&id={note_id1,note_id2}
```

or

```
POST /WorldClientAPI/notes/{folder_id}/note/{note_id1,note_id2}?session={session_id}
```

or

```
POST /WorldClientAPI/notes/{folder_id}/note/ids?session={session_id}&id={note_id1,note_id2,etc.}
```

POST data:

```
move={move_to_this_folder_id}
```

---

### Copy

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | note_id |
| copy | number | folder_id to copy to |

**Responses**

*success*

```json
{
    "success": true
}
```

*failure*

```json
{
    "error": "InvalidParameter",
    "parameter": "copy"
}
```

**Example Request**

```
POST /WorldClientAPI?session={session_id}&route=notes&folder={folder_id}&id={note_id1,note_id2,etc.}
```

or

```
POST /WorldClientAPI/notes/{folder_id}/note/{note_id}?session={session_id}
```

or

```
POST /WorldClientAPI/notes/{folder_id}/note/ids?session={session_id}&id={note_id1,note_id2,etc.}
```

POST data:

```
copy={copy_to_this_folder_id}
```

---

### Attach Message Attachments to a New Note

Adds the attachments from a message to a new note. When the note is saved, include the attachments list, and they will be included in the new note.

This works only with `new=1`. Sent for a saved note, it attaches nothing and the reply is an error. The user needs read access to the mail folder.

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| attach_from_message | number | 1 |
| mail_folder_id | number | Mail folder ID |
| message_id | number | Message ID |

**Responses**

*success*

```json
[
    {
        "name": string,
        "size": number,
        "mime_type": string,
        "temp": string // temporary file name on the server
    }
]
```

*failure*

```json
{
    "error": "Internal Server Error"
}
```

or

```json
{
    "error": "MissingParameter",
    "parameter": "mail_folder_id" // or "message_id"
}
```

`parameter` is `mail_folder_id` when it is missing, names no folder, or names a folder that is not a mail folder, and `message_id` when that is missing or `0`.

or

```json
{
    "error": "InvalidParameter",
    "parameter": "message_id"
}
```

when the mail folder has no message with that id.

or

```json
{
    "error": "InadequatePermissions"
}
```

*partial*

When some of the message's attachments are refused, the reply is an object instead of an array. It names the first refusal and lists the attachments that were attached.

```json
{
    "error": string,
    "error_message": string, // the reason, written for the user, when the server has one; not always present
    "attachments": [ // the attachments that were attached, as in the success response; may be empty
        {
            "name": string,
            "size": number,
            "mime_type": string,
            "temp": string
        }
    ]
}
```

`error` is `Oversized` (larger than the size limit), `ContentBlocked` (a blocked file type), otherwise `UploadRefused` (for example, removed by the virus scan).

**Example Request**

New Note:

```
POST /WorldClientAPI?session={session_id}&route=notes&folder={folder_id}&new=1&attachment=1
```

or

```
POST /WorldClientAPI/notes/{folder_id}/new/attachment?session={session_id}
```

POST data:

```
attach_from_message=1
mail_folder_id={number}
message_id={number}
```

---

## PUT

### Create Note

**Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| body | string | No | Plain text only |
| body_html | string | No | HTML allowed |
| color | number | No | Color code |
| contacts | string | No | Comma delimited list |
| categories | string | No | Comma delimited list |
| attachments | array or string | No | The objects returned by Upload Attachment or Attach Message Attachments with `new=1`, as a JSON array or as that array in a JSON string. Each `temp` can be used once. An entry whose `temp` is empty, 32 characters or longer, or contains `\ / : * ? " < > \|` is skipped. |
| top | number | No | Position |
| left | number | No | Position |
| height | number | No | Size |
| width | number | No | Size |

**Responses**

*success*

```json
{
    "success": true,
    "id": number // note_id
}
```

*failure*

```json
{
    "error": string // error_message
}
```

**Example Request**

```
PUT /WorldClientAPI?session={session_id}&route=notes&folder={folder_id}
```

or

```
PUT /WorldClientAPI/notes/{folder_id}?session={session_id}
```

---

### Update Note

When updating a note, submitting an empty property, such as `"body": ""` will result in the property being empty. However, if you do not submit the property at all, it will remain unchanged on the server.

**Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | number | Yes | note_id |
| body | string | No | Plain text only |
| body_html | string | No | HTML allowed |
| color | number | No | Color code |
| contacts | string | No | Comma delimited list |
| categories | string | No | Comma delimited list |
| top | number | No | Position |
| left | number | No | Position |
| height | number | No | Size |
| width | number | No | Size |

**Responses**

*success*

```json
{
    "success": true
}
```

*failure*

```json
{
    "error": string // error_message
}
```

**Example Request**

```
PUT /WorldClientAPI?session={session_id}&route=notes&folder={folder_id}&id={note_id}
```

or

```
PUT /WorldClientAPI/notes/{folder_id}/note/{note_id}?session={session_id}
```

---

## DELETE

### Delete Note

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | note_id |

**Responses**

*success*

```json
{
    "success": true
}
```

*failure*

```json
{
    "error": string // error_message
}
```

**Example Request**

```
DELETE /WorldClientAPI?session={session_id}&route=notes&folder={folder_id}&id={note_id1,note_id2,etc.}
```

or

```
DELETE /WorldClientAPI/notes/{folder_id}/note/{note_id}?session={session_id}
```

or

```
DELETE /WorldClientAPI/notes/{folder_id}/note/ids?session={session_id}&id={note_id1,note_id2,etc}
```

---

### Delete Attachment

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | note_id |
| attachment | number | attachment_id, the `id` of one of the note's attachments; the first is 1 |

**Responses**

*success*

```json
{
    "success": true,
    "attachments": [ // the note's remaining attachments
        {
            "name": string,
            "mime_type": string,
            "size": number,
            "id": number
        }
    ]
}
```

Those after the deleted attachment move down a place, so their `id`s change. Needs `can_edit` on the folder (write and delete).

*failure*

```json
{
    "error": string,
    "parameter": string,
    "error_message": string
}
```

| Field | Type | Description |
|-------|------|-------------|
| error | string | `InvalidParameter` when `attachment` is missing, is not a whole number, or is not the id of one of the note's attachments; otherwise the reason |
| parameter | string | The parameter the error is about, when there is one; `attachment` with `InvalidParameter` |
| error_message | string | When the note has no attachment with that id, the reason, written for the user |

Nothing is deleted when the request fails.

**Example Request**

```
DELETE /WorldClientAPI?session={session_id}&route=notes&folder={folder_id}&id={note_id}&attachment={attachment_id}
```

or

```
DELETE /WorldClientAPI/notes/{folder_id}/note/{note_id}/attachment/{attachment_id}?session={session_id}
```

---

## Errors

| Error | Description |
|-------|-------------|
| InvalidParameter | The parameter value returned had an invalid value |
| InadequatePermissions | The attempted action is not permitted on this note for this user |
| InvalidRequest | There were invalid parameters in the request |
