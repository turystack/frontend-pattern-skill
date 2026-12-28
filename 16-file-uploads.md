# File uploads

**Concept.** An upload is the one interaction where the client holds something
the server does not have yet, over a channel that fails halfway. That makes it
three problems wearing one control: **who is allowed to store the bytes**,
**what happens when the transfer dies mid-flight**, and **what the record
references while the file is still travelling** — and, on a phone, two more:
the app may be sent to the background mid-transfer, and the camera or the photo
library has to be asked for first.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · React ·
> TanStack · @turystack. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-frontend-pattern` › *How
> a section is written*.

---

**Rules defined here:** `UPL-1` · `UPL-2` · `UPL-3` · `UPL-4` · `UPL-5` ·
`UPL-6` · `UPL-7` · `UPL-8` · `UPL-9` — the law is the *Invariants* table below; every ❌ item cites the id
it violates.

## 🌐 Generic pattern (portable — stack-independent)

**UPL-1 — the client never holds the storage credential.**

The browser receives permission to perform **one** upload — scoped, expiring,
issued by the backend — and never a key that could write anything else. Anything
shipped to the client is public (`ARC-SEC-7`), so a storage credential in the
frontend is a storage credential in the hands of every user. **[UPL-1]**

**UPL-2 — the file gets an identity before the bytes move.**

The backend names the file first; the transfer then fills that name. Naming
afterwards means the moment between "bytes stored" and "record written" has no
owner, and whatever lands there when the tab closes is an orphan nobody will
ever find. **[UPL-2]**

**UPL-3 — the form checks every rule of the contract before anything is sent; the backend decides.**

Type, size, how many files and an image's pixels are checked in the client, all
of them, before the first request — against the limits the generated contract
declares, never constants typed again — so the person is told at the pick
instead of after a two-minute upload. An image's width and height are read from
the file for that. The check is a courtesy, not a control: the backend
re-decides, from the content rather than the extension or the client-declared
type and size, because the client was never the protection (`ARC-SEC-2`).
**[UPL-3]**

**UPL-4 — an upload has its own states, per file, and they are not the form's.**

Each file moves through its own states: selected; uploading, with progress and
a cancel; failed, with the reason and a retry that keeps the selection;
cancelled, back to selected; saved, with a way to replace it. These are the
outcomes of a remote operation (`ARC-ERR-8`), owned by the file control. The
form's submit waits for every file to be in place — it is inert, with that
reason, while any file is uploading or did not get there (`UPL-5`). A form that shows only its own
submitting state leaves the user watching a frozen screen with no idea whether
anything is moving, and no way to stop it. **[UPL-4]**

**UPL-5 — the record commits after the bytes land, and all of them.**

The write that references a file happens once the file exists. Writing first
produces rows pointing at nothing whenever the transfer fails — and those rows
render as broken images long after everyone forgot why.

With several files it is **all or nothing**: the record is written only when
every chosen file is in place. One that failed or was cancelled holds the submit,
with a reason that names it, until the person tries it again or takes it out —
the files already sent stay as they are. Saving without it is the person's
decision, made by removing it, never the form's, made in silence: five photos
chosen and four saved is a loss nobody was told about. **[UPL-5]**

**UPL-6 — a stored file inherits a lifetime.**

Every uploaded file is a copy of something with a retention decision behind it
(`ARC-DAT-5`). An upload flow that never says how long the file lives, or what
erasing the parent record does to it, is a store that only grows. **[UPL-6]**

**UPL-7 — a limit is said when a file breaks it.**

The upload area invites the pick and does not recite the rules: a line with the
types, the size, the count and the pixels is noise for everyone whose file fits
(`FRM-12`). The control carries what it can — the system's picker opens
filtered by the accepted types, the pick stops at the count — and the file that
does not serve is refused at once, before any byte moves, by a sentence that
names the file and states the rule (`photo.png is 300 × 200 px; the minimum is
400 × 400 px`). The good files of the same pick stay. When the account is over
its quota, the control stays on screen, inert, with that reason (`ARC-ERR-9`).
**[UPL-7]**

**UPL-8 — a native transfer survives the app leaving the screen.**

A phone backgrounds the app whenever a call arrives or the person switches
away. A native upload runs in the system's background transfer — a background
`URLSession` on iOS, `WorkManager` on Android — so it continues while the app
is suspended and reports back when it resumes. If the upload permission expires
before the bytes land, the transfer asks the backend for a fresh one and
resumes, instead of failing a file that was nearly there. **[UPL-8]**

**UPL-9 — an upload never depends on one OS permission.**

How a device permission is asked and how its denial reads — in context, never
at launch, one line of why, a denied state with `Open Settings`, never a
re-prompt loop — is `UST-13` in 07-ui-states-and-feedback.md. What is specific
to an upload is that a refused permission closes one way in, never the upload:
when the camera is off, picking a file or a photo stays live beside the denied
state; and the system's own picker (photos, files), which needs no permission at
all, is preferred whenever it is enough, so the prompt is asked only for what
the picker cannot do. **[UPL-9]**

### Invariants (the law the gates enforce)

| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| UPL-1 | The client receives a scoped, expiring permission for one upload — never a storage credential | Same | constitutional | `gate:no-storage-credential` | Flow / ❌ |
| UPL-2 | The backend assigns the file's identity before the transfer starts | Same | constitutional | `manual` | Flow / ❌ |
| UPL-3 | The form checks every limit of the generated contract (type, size, count, image pixels) before the first request, none typed by hand; the backend re-decides from content | Same, from the generated client's schema | constitutional | `manual` | Validation / ❌ |
| UPL-4 | Per file: selected / uploading (progress + cancel) / failed (reason + retry, selection kept) / cancelled / saved (replace); the form's submit waits, inert with its reason, until every file is in place | Same, from native-molda's `TransferProgress` | constitutional | `test:upload-states` | States / ❌ |
| UPL-5 | The referencing write commits only after the bytes of every chosen file are stored — all or nothing; a failed or cancelled file holds the submit until it is retried or removed | Same | constitutional | `manual` | Flow / ❌ |
| UPL-6 | A stored file declares its lifetime and what erasing its parent does to it | Same | constitutional | `manual` | Lifetime |
| UPL-7 | The upload area does not recite the limits; a file that breaks one is refused at the pick, before any request, by a sentence with the rule; over quota the control stays, inert, with the reason | Same | constitutional | `manual` | Validation / ❌ |
| UPL-8 | A native upload runs in the system's background transfer and survives backgrounding; an expired permission is re-signed and the transfer resumes | native-molda `BackgroundUploader` (background `URLSession` · WorkManager); re-sign through its `sign` | constitutional | `manual` | Native / ❌ |
| UPL-9 | A denied camera/photos/files permission closes one way in, never the upload: the other ways in stay live beside the denied state (`UST-13`); the permission-free system picker is preferred when enough | iOS `AVCaptureDevice`/`PHPhotoLibrary` request · Android `ActivityResultContracts.RequestPermission`; `Open Settings` opens the app's settings | constitutional | `manual` | Native / ❌ |

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows is how the Turystack frontend expresses them.

| ID | Law | How this stack expresses it | Mobile (iOS · Android) |
|---|---|---|---|
| `ARC-SEC-2` | The backend is the authorization authority. | the client's size/type check is UX; the backend decides | same |
| `ARC-SEC-7` | Secrets never reach the bundle. | the reason `UPL-1` exists at all | same |
| `ARC-SEC-11` | A credential has a single owner. | the permission is issued per upload and expires | same |
| `ARC-ERR-8` | A remote read has five outcomes, all decided. | `UPL-4` is that law applied to a transfer | same |
| `ARC-ERR-9` | A limit of the account is stated, never hidden. | over quota makes the control inert **with the reason**, never removes it | same |
| `ARC-CON-1` | Every write declares its consistency strategy. | `UPL-5`: the bytes of every file first, then the record | same |
| `ARC-DAT-5` | A derived copy inherits the lifetime of its source. | `UPL-6` | same |

---

## 🛠️ Project-specific (TypeScript · React · TanStack · @turystack)

### Flow

The frontend never talks to the storage provider on its own terms. The backend
(`@turystack/nestjs-storage`) issues the permission and names the file; the
client transfers and then reports back:

```text
1. client asks the API to start an upload   POST /files/sign-upload { context, file_name, content_type, size_bytes,
                                              image_width, image_height — a context with image bounds }
2. API answers                              temp key + scoped, expiring permission (upload.url + fields)
3. client transfers the bytes               progress, cancellable  (UPL-4)
4. client submits the form                  once every file is in place: the owning domain's write, with the temp keys from step 2
5. API commits the record                   after confirming the object exists (UPL-5)
```

`/files` is the path the app passes to `StorageModule.register`; both calls go
through the generated SDK. A stored private file is read back with
`POST /files/sign-download { context, key }` — the key the row's read answered —
and the URL it returns is opened, never kept.

Step 2 is what keeps `UPL-1` and `UPL-2` true at the same time: the identity and
the permission are issued together, by the side that owns both.

### Validation

The generated contract already declares every limit (`ARC-CTR-1`): the field's
`FileSchema` · `ImageSchema` carries the largest size, the accepted MIME types,
how many files and, for an image, its dimension constraints; the `sign-upload`
body is one variant per context, with `content_type` as that context's enum and
`size_bytes` bounded by its ceiling. A context with image bounds also takes
`image_width` and `image_height`, optional integers with the bound as `minimum`
(and `maximum`, when there is one). Read them from the generated schema instead
of re-typing constants into the component. The client uses them twice, both
before the first request:

- **at the pick** — `accept`, `maxSize`, `maxFiles` and `imageBounds` of
  react-ui's `Uploader`, fed from the field's `x-accept`, `x-max-size`,
  `maxItems` and `x-min-width`/`x-max-width` (and height) extensions; the
  control reads the pixels, lists each refused file with its reason and reports
  it (`onReject`). `hideLimits` leaves out the line that recites the rules
  (`UPL-7`);
- **at the signature** — the body is parsed with the generated `sign-upload`
  schema before it is sent. In a context with image bounds the front always
  sends `image_width` and `image_height`, read from the file
  (`createImageBitmap`): under the minimum, the parse refuses it here and the
  route would answer 400. They are optional only for a client that cannot decode
  the image.

Neither is the decision: the backend measures the stored file when the record is
written, whatever was declared.

When the limit is put into words outside react-ui's `Uploader`, `x-max-size`
becomes "5 MB" through `formatBytes` from `@turystack/units`, in the system the
ceiling was declared in — `{ system: 'binary' }` for a `mebibytes(5)` limit,
which SI prints as "5.2 MB" — never `maxSize / 1024 / 1024` or a "5 MB"
typed into the copy (`TXT-8`).

Over quota, the control is inert with the quota's reason (`disabledReason`,
`UST-8`), still on screen.

### States

The control renders every state, per file, and each has intentional UI — a
spinner is not a state (`ARC-ERR-8`):

| State | What the user gets |
|---|---|
| selected | file name, size, remove action |
| uploading | determinate progress **and** a cancel affordance |
| failed | the reason (the error's text by its code, `ERR-9`), plus retry — the selection is not lost |
| cancelled | back to selected; nothing was written |
| saved | the reference, and a way to replace it |

Progress belongs to the file, not to the form: two files upload at their own
pace, and the submit button waits for both — inert, with "Wait for the uploads
to finish" as its reason while any is uploading, and naming the file that did not
get there while one is failed or cancelled (`UPL-5`).

react-ui's `Uploader` renders every state from `items` the app owns
(`selected · uploading · failed · canceled · saved`), with Cancel, Retry,
Replace and Remove as events (`onCancel`, `onRetry`, `onReplace`, `onRemove`);
it never transfers — the app's upload code does, and writes each item's
`status` and `progress` back. Its limits (`accept`, `maxSize`, `maxFiles`,
`imageBounds`) come from the field's `x-` extensions, and `disabledReason`
covers over quota. The submit takes
`disabledReason={componentMessages.uploader.waitForUploads}` (`const componentMessages = useTuryMessages()`) while any item is
`uploading`, and the app's own sentence while any is `failed` or `canceled`
(`photo.png was not sent. Try again or remove it.`): the write runs only when
every item is `saved`.

### Native

- **Background transfer** (`UPL-8`) — native-molda's `BackgroundUploader`: iOS
  `BackgroundUploader(identifier:policy:sign:)` (MoldaRuntime, a background
  `URLSession`; the app delegate's `handleEventsForBackgroundURLSession` is passed
  to `handleEvents(completionHandler:)`), Android `BackgroundUploader(context,
  policy, sign)` (`molda-upload-android`, WorkManager; created in
  `Application.onCreate`). `sign` is the generated `sign-upload` call; a refused
  or expiring signature is re-signed and the file goes again from byte 0, its
  state stays `uploading`/`resigning`; `updates(for:)` · `updates(id)` give the
  `UploadState` the per-file states of `UPL-4` are drawn from.
- **Permission** (`UPL-9`, `UST-13`) — the tap on "Take photo" goes through
  `TuryDeviceAccess`, which shows the reason line, then the system prompt
  (`AVCaptureDevice.requestAccess` · `ActivityResultContracts.RequestPermission`).
  Denied → `TuryDeviceAccessPrompt` shows "Camera access is off" with `Open
  Settings`, and "Choose a file" stays live beside it. The system photo picker (`PhotosPicker` ·
  the Android photo picker) needs no permission and is preferred when it is
  enough.

### Lifetime

State it where the file is introduced (`UPL-6`): how long the object lives, and
whether erasing the parent record erases it. If the answer is "the file
survives", that is a decision someone made — write it down rather than
discovering it during an erasure request.

### ❌ Never do

```tsx
// ❌ [UPL-1] a storage credential in the client — public by construction
const client = new StorageClient({ accessKey: import.meta.env.VITE_S3_KEY })

// ❌ [UPL-5] writing the record before the bytes exist
await createDocument({ url: expectedUrl }) // the transfer may still fail
await upload(file)

// ❌ [UPL-3] trusting the client-declared type as the decision
if (file.type === 'application/pdf') { /* the backend must re-decide */ }

// ❌ [UPL-4] the form's submitting state standing in for the transfer's
<Button loading={form.formState.isSubmitting}>Send</Button> // no progress, no cancel

// ❌ [UPL-4, ARC-ERR-8] a failed transfer that discards the selection
onError: () => setFile(null)

// ❌ [ARC-ERR-9] hiding the control when the account is over quota
{withinQuota && <FileField … />} // it stays, inert, with the reason

// ❌ [ARC-CTR-1] re-typing the contract's limits into the component
const MAX_SIZE = 5 * 1024 * 1024 // already declared by the API schema

// ❌ [UPL-7] the rules recited to everyone, above a control that already refuses what breaks them
<Typography>PNG or JPEG, up to 5 MB, at most 3 files, at least 400 × 400 px</Typography>

// ❌ [UPL-3] a rule met only after the upload — the pixels were readable at the pick
await signUpload({ context, content_type: file.type, file_name: file.name, size_bytes: file.size }) // image_width and image_height left out

// ❌ [UPL-5] the files that failed dropped from the write — five chosen, four saved, nobody told
await createProduct({ photos: items.filter((item) => item.status === 'saved') })

// ❌ [UPL-4] the submit live while a file is still uploading — the record would reference nothing
<Button type="submit">Save</Button>
```
```swift
// ❌ [UPL-8] a foreground session — the transfer dies the moment the app is backgrounded
URLSession.shared.upload(for: request, fromFile: fileURL)

// ❌ [UST-13, UPL-9] the camera asked at launch, with no reason, and a denial that leaves nothing to do
.onAppear { AVCaptureDevice.requestAccess(for: .video) { _ in } }
```
