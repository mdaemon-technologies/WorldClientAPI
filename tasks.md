[Home](README.md) | [Authenticate](authenticate.md) | [Settings](settings.md) | [Folders](folders.md) | [Compose](compose.md) | [Messages](messages.md) | [Contacts](contacts.md) | [Events](events.md) | [Tasks](tasks.md) | [Notes](notes.md) | [Documents](documents.md) | [RTC](rtc.md) | [Categories](categories.md) | [Reminders](reminders.md) | [Recorder](recorder.md) | [FreeBusy](freebusy.md) | [Cloud Storage](cloud-storage.md) | [Conversations](conversations.md) | [Ping](ping.md)

---

# Tasks

## Requests

### GET
- [Single Task](#single-task)
  - [Recurrence Details](#recurrence-details)
- [All Tasks](#all-tasks)
- [Sort Tasks](#sort-tasks)
- [Search Tasks](#search-tasks)
- [Download Attachment](#download-attachment)

### POST
- [Upload Attachment](#upload-attachment)
- [Move](#move)
- [Copy](#copy)
- [Attach Message Attachments to a New Task](#attach-message-attachments-to-a-new-task)

### PUT
- [Create Task](#create-task)
- [Update Task](#update-task)
  - [Remove Recurrence](#remove-recurrence)
- [Complete Task](#complete-task)

### DELETE
- [Delete Task](#delete-task)
- [Delete Occurrence](#delete-occurrence)
- [Delete Attachment](#delete-attachment)

---

## Required URI Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| route | string | `tasks` |
| folder | number | folder_id |

---

## GET

### Single Task

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | task_id |

**Responses**

*success*

```json
{
    "id": number,
    "subject": string,
    "notes": string,
    "notes_html": string,
    "overdue": boolean,
    "completed": boolean,
    "completed_date": string,
    "percent_complete": number,
    "priority": number,
    "status": number,
    "private": boolean,
    "due": string,
    "start": string,
    "categories": string,
    "reminder": string,
    "estimated_hours": number,
    "actual_hours": number,
    "mileage": string,
    "billing": string,
    "companies": string,
    "recurrence": {
    },
    "attachments": [
        {
            "name": string,
            "mime_type": string,
            "size": number,
            "id": number
        }
    ],
    "permissions": {
        "can_create": boolean,
        "can_insert": boolean,
        "can_delete": boolean,
        "can_edit": boolean,
        "can_read": boolean,
        "can_write": boolean
    }
}
```

| Field | Type | Description |
|-------|------|-------------|
| id | number | Task identifier |
| subject | string | Task subject |
| notes | string | text/plain formatted string appears in DESCRIPTION field of ics file |
| notes_html | string | text/HTML formatted string appears in X-ALT-DESC field of ics file |
| overdue | boolean | Whether task is overdue |
| completed | boolean | Whether task is completed |
| completed_date | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| percent_complete | number | 0 to 100 |
| priority | number | 0 = Low, 1 = Normal, 2 = High |
| status | number | 0 = Not Started, 1 = In Progress, 2 = Completed, 3 = Waiting on someone else, 4 = Deferred |
| private | boolean | Whether task is private |
| due | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| start | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| categories | string | comma delimited list |
| reminder | string | ISO-8601 Date YYYY-MM-DDTHH:mm+/-HH:mm |
| estimated_hours | number | Estimated hours for task |
| actual_hours | number | Actual hours spent |
| mileage | string | Mileage information |
| billing | string | Billing information |
| companies | string | Associated companies |
| recurrence | object | Returned when the task is recurring (detailed below) |
| attachments | array | Array of attachment objects |
| attachments.id | number | The attachment's position among the task's files, starting at 1. Deleting an attachment renumbers the ones after it. A link attachment, or one with no file name, is not listed but keeps its place, so the numbers can have gaps. |
| permissions | object | The user's rights in the task's folder, not per task. `can_edit` means write and delete. |

*failure*

```json
{
    "error": string
}
```

**Example Request**

```
GET /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}&id={task_id}
```

or

```
GET /WorldClientAPI/tasks/{folder_id}/task/{task_id}?session={session_id}
```

---

### Recurrence Details

```json
"recurrence": {
    "start": string,
    "end": string,
    "type": number,
    "sub_type": number,
    "interval": number,
    "instance": number,
    "day_of_week_bit_mask": number,
    "day_of_month": number,
    "month_of_year": number,
    "occurrences": number,
    "sliding": boolean,
    "last_occurrence": boolean
}
```

| Field | Type | Description |
|-------|------|-------------|
| start | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| end | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| type | number | Recurrence type |
| sub_type | number | Recurrence sub-type |
| interval | number | Recurrence interval |
| instance | number | Instance number |
| day_of_week_bit_mask | number | Bitmask for days of week |
| day_of_month | number | Day of month |
| month_of_year | number | Month of year |
| occurrences | number | Number of occurrences |
| sliding | boolean | Whether recurrence slides |
| last_occurrence | boolean | True if the task is the last occurrence of a series |

#### Type Values

| Value | Description |
|-------|-------------|
| 0 | Not recurring |
| 1 | Recurs daily |
| 2 | Recurs weekly |
| 3 | Recurs monthly |
| 4 | Recurs yearly |

#### Sub-Type Values

**Daily**

| Value | Description |
|-------|-------------|
| 0 | Recur every `interval` day(s). If `sliding` is true, regenerate new task `interval` day(s) after each task is completed |
| 1 | Recur every workday |

**Weekly**

| Value | Description |
|-------|-------------|
| 1 | Recur every `interval` week(s) |
| 0 | (`sliding` must be true) Regenerate new task `interval` week(s) after each task is completed |

**day_of_week_bit_mask** (send 3 for Sunday and Monday, 5 for Sunday and Tuesday, etc.)

| Value | Day |
|-------|-----|
| 1 | Sunday |
| 2 | Monday |
| 4 | Tuesday |
| 8 | Wednesday |
| 16 | Thursday |
| 32 | Friday |
| 64 | Saturday |

**Monthly**

| Value | Description |
|-------|-------------|
| 2 | Recur every `day_of_month` day every `interval` month(s). If `sliding` is true, regenerate new task `interval` month(s) after each task is completed |
| 3 | Recur every `instance` (first, second, third, fourth, or last) `day_of_week_bit_mask` every `interval` month(s) |

**Yearly**

| Value | Description |
|-------|-------------|
| 2 | `day_of_month` `month_of_year`. If `sliding` is true, regenerate new task `interval` year(s) after each task is completed |
| 3 | Every `instance` `day_of_week_bit_mask` `month_of_year` |

#### Additional Notes

- **occurrences**: Number of occurrences for this task
- **end**: End the occurrences by this date. For no end date, send the year `4500` like so `4500-01-01T00:00:00+05:00`
- **last_occurrence**: True if the task is the last occurrence of a series

---

### All Tasks

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| page | number | Page number |
| max_per_page | number | Optional - uses default setting if not provided |

**Responses**

*success*

```json
{
    "tasks": [],
    "permissions": {
        "can_edit": boolean,
        "can_delete": boolean,
        "can_write": boolean
    },
    "sort_column": string,
    "sort_ascending": boolean,
    "page": number,
    "pages": number,
    "total": number
}
```

| Field | Type | Description |
|-------|------|-------------|
| tasks | array | Array of task objects |
| permissions | object | User permissions for this folder |
| sort_column | string | Current sort column |
| sort_ascending | boolean | Sort direction |
| page | number | Current page |
| pages | number | Total pages |
| total | number | Total number of tasks |

`tasks` is filled with task objects like above minus the following properties:

- notes, recurrence, attachments, reminder, estimated_hours, actual_hours, mileage, billing, companies, private

plus the following properties:

| Field | Type | Description |
|-------|------|-------------|
| has_attachments | boolean | Whether task has attachments |
| recurring | boolean | Whether task is recurring |

*failure*

```json
{
    "error": string
}
```

**Example Request**

```
GET /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}&page={page_number}
```

or

```
GET /WorldClientAPI/tasks/{folder_id}/page/{page_number}?session={session_id}
```

---

### Sort Tasks

To change the sort order and sort column, include these parameters with any GET request for multiple tasks.

**sort_column options:**

`"complete"`, `"start_date"`, `"due_date"`, `"status"`, `"subject"`, `"categories"`, `"priority"`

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
    "tasks": []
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
GET /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}&page={page_number}&sort_column={sort_column}&sort_ascending={boolean}
```

or

```
GET /WorldClientAPI/tasks/{folder_id}/page/{page_number}?session={session_id}&sort_column={sort_column}&sort_ascending={boolean}
```

---

### Search Tasks

The search value searches on the following properties:

- subject
- notes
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
    "tasks": []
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
GET /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}&page={page_number}&search={string}
```

or

```
GET /WorldClientAPI/tasks/{folder_id}/page/{page_number}?session={session_id}&search={string}
```

---

### Download Attachment

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | task_id |
| attachment | number | attachment_id |

or

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | task_id |
| download | number | attachment_id (deprecated) |

**Responses**

*success*

Download begins

*failure*

The folder is checked first, and a failure there comes back as JSON before any download starts: `{"error": "InvalidParameter", "parameter": "folder"}` when the folder does not exist or is not a tasks folder, or `{"error": "InadequatePermissions"}` without `can_read`. Without `id` the request is not a download: it is answered as [All Tasks](#all-tasks). Otherwise:

- `401 Unauthorized`
- `404 Not Found`
- `500 Internal Server Error`

**Example Request**

```
GET /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}&id={task_id}&attachment={attachment_id}
```

or

```
GET /WorldClientAPI/tasks/{folder_id}/task/{task_id}/attachment/{attachment_id}?session={session_id}
```

---

## POST

### Upload Attachment

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | task_id (for saved tasks) |
| new | number | 1 (for unsaved tasks) |
| attachment | number | 1 |

or

| Parameter | Type | Description |
|-----------|------|-------------|
| upload | number | 1 (deprecated) |

**Responses**

*success*

The reply is an array. For a saved task (`id`), the files are added to the task at once and the reply is the task's whole attachment list:

```json
[
    {
        "name": string,
        "mime_type": string,
        "size": number,
        "id": number
    }
]
```

For a new task (`new=1`), the files are held on the server and the reply lists only the files just uploaded. Send them as `attachments` when you [create the task](#create-task).

```json
[
    {
        "name": string,
        "size": number,
        "temp": string,
        "mime_type": string
    }
]
```

| Field | Type | Description |
|-------|------|-------------|
| id | number | The attachment's position, as in [Single Task](#single-task) |
| temp | string | Temporary file name on the server; it can be used once |

One request can carry several files. A saved task needs `can_edit` on the folder (write and delete); a new task needs `can_insert`.

*failure*

```json
{
    "error": string
}
```

`error` is a message in the user's language when the user lacks the right, or a file is larger than the size limit, has a blocked type or is refused by the virus scan. Otherwise it is `InternalError` (for example, a file with no name, or a task that cannot be read or saved). The first refused file fails the whole request: nothing is added to a saved task, and for a new task the files before it are not returned.

A request with no file part returns `{}` for a new task, and `InternalError` for a saved task.

**Example Request**

Known Task:

```
POST /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}&id={task_id}&attachment=1
```

or

```
POST /WorldClientAPI/tasks/{folder_id}/task/{task_id}/attachment?session={session_id}
```

New Task:

```
POST /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}&new=1&attachment=1
```

or

```
POST /WorldClientAPI/tasks/{folder_id}/new/attachment?session={session_id}
```

---

### Move

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | task_id |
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
POST /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}&id={task_id1,task_id2,etc}
```

or

```
POST /WorldClientAPI/tasks/{folder_id}/task/{task_id}?session={session_id}
```

or

```
POST /WorldClientAPI/tasks/{folder_id}/task/ids?session={session_id}&id={task_id1,task_id2,etc.}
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
| id | number | task_id |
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
POST /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}&id={task_id1,task_id2,etc.}
```

or

```
POST /WorldClientAPI/tasks/{folder_id}/task/{task_id}?session={session_id}
```

or

```
POST /WorldClientAPI/tasks/{folder_id}/task/ids?session={session_id}&id={task_id1,task_id2,etc.}
```

POST data:

```
copy={copy_to_this_folder_id}
```

---

### Attach Message Attachments to a New Task

Adds the attachments from a message to a new task. When the task is saved, include the attachments list, and they will be included in the new task.

This works only with `new=1`. Sent for a saved task, it attaches nothing and the reply is an error. The user needs read access to the mail folder.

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
        "temp": string
    }
]
```

| Field | Type | Description |
|-------|------|-------------|
| name | string | Attachment name |
| size | number | Attachment size in bytes |
| mime_type | string | MIME type |
| temp | string | Temporary file name on the server |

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
    "parameter": string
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
    "error_message": string,
    "attachments": [
        {
            "name": string,
            "size": number,
            "mime_type": string,
            "temp": string
        }
    ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| error | string | `Oversized` (larger than the size limit), `ContentBlocked` (a blocked file type), otherwise `UploadRefused` (for example, removed by the virus scan) |
| error_message | string | The reason, written for the user, when the server has one; not always present |
| attachments | array | The attachments that were attached, as in the success response; may be empty |

**Example Request**

New Task:

```
POST /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}&new=1&attachment=1
```

or

```
POST /WorldClientAPI/tasks/{folder_id}/new/attachment?session={session_id}
```

POST data:

```
attach_from_message=1
mail_folder_id={number}
message_id={number}
```

---

## PUT

### Create Task

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| subject | string | Task subject |
| notes | string | Task notes |
| completed | boolean | Completion status |
| completed_date | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| percent_complete | number | Completion percentage (0-100) |
| priority | number | Priority level |
| status | number | Task status |
| private | boolean | Private flag |
| estimated_hours | number | Estimated hours |
| actual_hours | number | Actual hours |
| mileage | string | Mileage information |
| billing | string | Billing information |
| companies | string | Associated companies |
| due | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| start | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| categories | string | Comma delimited list |
| reminder | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| recurrence:start | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| recurrence:end | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| recurrence:type | number | Recurrence type |
| recurrence:sub_type | number | Recurrence sub-type |
| recurrence:interval | number | Recurrence interval |
| recurrence:instance | number | Instance number |
| recurrence:day_of_week_bit_mask | number | Day of week bitmask |
| recurrence:day_of_month | number | Day of month |
| recurrence:day_of_year | number | Day of year |
| recurrence:occurrences | number | Number of occurrences |
| recurrence:sliding | boolean | Sliding recurrence |
| attachments | array or string | The objects returned by Upload Attachment or Attach Message Attachments with `new=1`, as a JSON array or as that array in a JSON string. Each `temp` can be used once. An entry whose `temp` is empty, 32 characters or longer, or contains `\ / : * ? " < > \|` is skipped. |

If sending a `Request={base_64_encoded_json_string}` or a JSON body you can send `{"recurrence":{"start":string,"end":string, ...}}`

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
    "error": string
}
```

**Example Request**

```
PUT /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}
```

or

```
PUT /WorldClientAPI/tasks/{folder_id}?session={session_id}
```

---

### Update Task

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | task_id (required) |

**Optional Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| subject | string | Task subject |
| notes | string | Task notes |
| completed | boolean | Completion status |
| completed_date | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| percent_complete | number | Completion percentage (0-100) |
| priority | number | Priority level |
| status | number | Task status |
| private | boolean | Private flag |
| estimated_hours | number | Estimated hours |
| actual_hours | number | Actual hours |
| mileage | string | Mileage information |
| billing | string | Billing information |
| companies | string | Associated companies |
| due | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| start | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| categories | string | Comma delimited list |
| reminder | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| recurrence:start | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| recurrence:end | string | ISO-8601 Date YYYY-MM-DDTHH:mm:ss+/-HH:mm |
| recurrence:type | number | Recurrence type |
| recurrence:sub_type | number | Recurrence sub-type |
| recurrence:interval | number | Recurrence interval |
| recurrence:instance | number | Instance number |
| recurrence:day_of_week_bit_mask | number | Day of week bitmask |
| recurrence:day_of_month | number | Day of month |
| recurrence:day_of_year | number | Day of year |
| recurrence:occurrences | number | Number of occurrences |
| recurrence:sliding | boolean | Sliding recurrence |

> **Note:** You do not include the attachments array when updating a task.

**Example Request**

```
PUT /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}&id={task_id}
```

or

```
PUT /WorldClientAPI/tasks/{folder_id}/task/{task_id}?session={session_id}
```

If sending a `Request={base_64_encoded_json_string}` you can send `{"recurrence":{"start":string,"end":string, ...}}`

**Example Update JSON Request**

```json
{
    "id": 1,
    "subject": "Get Something Done",
    "completed": false,
    "percent_complete": 20,
    "priority": 2,
    "start": "2018-10-02T00:00:00+06:00Z",
    "recurrence": {
        "type": 1,
        "sub_type": 0,
        "interval": 3,
        "start": "2018-10-02T00:00:00+06:00Z",
        "sliding": true
    }
}
```

Also remember to URI encode the base64 string.

```
PUT /WorldClientAPI?session={session_id}&route=tasks&folder=1&request=eyJzdWJqZWN0IjoiR2V0IFNvbWV0aGluZyBEb25lIiwiY29tcGxldGVkIjpmYWxzZSwicGVyY2VudF9jb21wbGV0ZSI6MjAsInByaW9yaXR5IjoyLCJzdGFydCI6IjIwMTgtMTAtMDJUMDA6MDA6MDArMDY6MDBaIiwicmVjdXJyZW5jZSI6eyJ0eXBlIjoxLCJzdWJfdHlwZSI6MCwiaW50ZXJ2YWwiOjMsInN0YXJ0IjoiMjAxOC0xMC0wMlQwMDowMDowMCswNjowMFoiLCJzbGlkaW5nIjp0cnVlfX0%3D
```

---

### Remove Recurrence

To remove the recurrence from a task, send `"recurrence": { "type": 0 }`

**Example Request**

```
PUT /WorldClientAPI?session={session_id}&route=tasks&folder=1&id=1&recurrence:type=0
```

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
    "error": string
}
```

---

### Complete Task

Set the task to complete or incomplete.

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | task_id |
| complete | boolean | Completion status |
| percent_complete | number | Optional - if complete=false you can include the percent_complete |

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
    "error": string
}
```

**Example Request**

```
PUT /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}&id={task_id}
```

or

```
PUT /WorldClientAPI/tasks/{folder_id}/task/{task_id}?session={session_id}
```

PUT data:

```json
{
    "complete": boolean,
    "percent_complete": number
}
```

> **Note:** percent_complete must be an unsigned integer

---

## DELETE

### Delete Task

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | task_id |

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
    "error": string
}
```

**Example Request**

```
DELETE /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}&id={task_id1,task_id2,etc.}
```

or

```
DELETE /WorldClientAPI/tasks/{folder_id}/task/{task_id}?session={session_id}
```

or

```
DELETE /WorldClientAPI/tasks/{folder_id}/task/ids?session={session_id}&id={task_id1,task_id2,etc.}
```

---

### Delete Occurrence

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | task_id |
| occurrence | number | 1 |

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
    "error": string
}
```

**Example Request**

```
DELETE /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}&id={task_id}&occurrence=1
```

or

```
DELETE /WorldClientAPI/tasks/{folder_id}/task/{task_id}/occurrence?session={session_id}
```

---

### Delete Attachment

**Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | task_id |
| attachment | number | attachment_id, the `id` of one of the task's attachments; the first is 1 |

**Responses**

*success*

```json
{
    "success": true,
    "attachments": [
        {
            "name": string,
            "mime_type": string,
            "size": number,
            "id": number
        }
    ]
}
```

`attachments` lists the task's remaining attachments. Those after the deleted one move down a place, so their `id`s change. Needs `can_edit` on the folder (write and delete).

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
| error | string | `InvalidParameter` when `attachment` is missing, is not a whole number, or is not the id of one of the task's attachments; otherwise the reason |
| parameter | string | The parameter the error is about, when there is one; `attachment` with `InvalidParameter` |
| error_message | string | When the task has no attachment with that id, the reason, written for the user |

Nothing is deleted when the request fails.

**Example Request**

```
DELETE /WorldClientAPI?session={session_id}&route=tasks&folder={folder_id}&id={task_id}&attachment={attachment_id}
```

or

```
DELETE /WorldClientAPI/tasks/{folder_id}/task/{task_id}/attachment/{attachment_id}?session={session_id}
```

---

## Errors

| Error | Description |
|-------|-------------|
| InvalidParameter | The parameter value returned had an invalid value |
| InadequatePermissions | The attempted action is not permitted on this task for this user |
| InvalidRequest | There were invalid parameters in the request |
