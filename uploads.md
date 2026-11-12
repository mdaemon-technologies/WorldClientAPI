# Uploads

> File upload handling for MDaemon Webmail.

## Navigation

[Home](README.md) | [Authenticate](authenticate.md) | [Settings](settings.md) | [Folders](folders.md) | [Compose](compose.md) | [Messages](messages.md) | [Contacts](contacts.md) | [Events](events.md) | [Tasks](tasks.md) | [Notes](notes.md) | [Documents](documents.md) | [RTC](rtc.md) | [Categories](categories.md) | [Reminders](reminders.md) | [Recorder](recorder.md) | [FreeBusy](freebusy.md) | [Cloud Storage](cloud-storage.md) | [Conversations](conversations.md) | [Ping](ping.md)

---

## Contents

- [Form Setup](#form-setup)
- [PIM Attachments](#pim-attachments)
- [Compose Attachments](#compose-attachments)

---

## Form Setup

Some upload routes allow for multiple attachments. The example below uses the `documents` route, but other routes are available.

A plain HTML form cannot send an `Authorization` header, so the session ID goes in the `action` URL. When CSRF tokens are on, the token goes there too, URL-encoded: the server checks it before it reads a `multipart/form-data` body, so a `CSRFToken` field inside the form is never seen and the request is refused with `403 Forbidden`. See [CSRF Token](authenticate.md#csrf-token).

```html
<form enctype="multipart/form-data" method="post" action="/WorldClientAPI/documents/{folder_id}?session={session_id}&CSRFToken={csrf_token}">
  <input type="file" name="Attachment" multiple="multiple" />
</form>
```

A script (`fetch` or `XMLHttpRequest`) can send `Authorization: Bearer {session_id}` and `X-CSRF-Token: {csrf_token}` as headers instead.

Each file is one part of a `multipart/form-data` request body:

- The part's form field name begins with `Attachment` (for example `Attachment` or `Attachment:0`). `file` and `upload` (lower case) are file fields too: every route takes them except [Compose Attachments](#compose-attachments), which refuses them, and the inline image route needs one of them. The name `Attachments` itself is not a file field, and a part under any other name is read as an ordinary form field.
- The part has a non-empty `filename`. A part without one is ignored. Any path in the filename is removed.
- In the part's `Content-Disposition` header, `name` comes before `filename`, as browsers and HTTP libraries write it.
- The part's `Content-Type` is the file's MIME type. Compose keeps it for the attachment (taking the type from the extension when it is missing or `application/octet-stream`), and a PIM upload for a new item returns it as `mime_type` in the reply; for a saved item the reply lists each attachment's stored type instead. A download, and a document's `mime_type`, take the type from the file name's extension, not from this header.

---

## PIM Attachments

Each type of PIM (Personal Information Management) item allows the addition of attachments. This includes:

- `events`
- `contacts`
- `tasks`
- `notes`

Uploaded PIM attachments accept multiple files at once.

**XMLHttpRequest Example**

If using an `XMLHttpRequest` to upload files, use a form field name that begins with `Attachment`:

```javascript
let data = new FormData();
files.forEach(file => {
  data.append("Attachment", file);
});

let xhr = new XMLHttpRequest();

// ... configure xhr ...

// For existing contact
xhr.open("POST", "/WorldClientAPI/contacts/personal/contact/{guid}/attachment");
xhr.send(data);
```

**For New Items**

```javascript
xhr.open("POST", "/WorldClientAPI/contacts/personal/new/attachment");
xhr.send(data);
```

See Upload Attachment for [contacts](contacts.md#upload-attachment), [events](events.md#upload-attachment), [tasks](tasks.md#upload-attachment) and [notes](notes.md#upload-attachment) for the rights each needs and the responses.

---

## Compose Attachments

Uploading attachments to a message being composed is the same as in [PIM Attachments](#pim-attachments): the form field name must begin with `Attachment`. A request with a file under `file` or `upload` is refused with `UploadRefused`, and nothing in it is attached.

```javascript
let data = new FormData();
files.forEach((file, i) => {
  data.append(`Attachment:${i}`, file);
});

let xhr = new XMLHttpRequest();

// ... configure xhr ...

xhr.open("POST", "/WorldClientAPI/compose/{compose_id}/attachment");
xhr.send(data);
```

**Inline Images**

An inline image is the exception: its form field name must be `file` or `upload` (lower case, not `Attachment`), and it goes to the `attachment/inline` route. A request with a file under an `Attachment` field is refused there with `UploadRefused`. Send one image per request; the response carries its URL.

```javascript
let data = new FormData();
data.append("file", image); // Note: "file" or "upload" instead of "Attachment"

let xhr = new XMLHttpRequest();

// ... configure xhr ...

xhr.open("POST", "/WorldClientAPI/compose/{compose_id}/attachment/inline");
xhr.send(data);
```

See [Upload Attachment](compose.md#upload-attachment) and [Upload Inline Image](compose.md#upload-inline-image) for the responses.
