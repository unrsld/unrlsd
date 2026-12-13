# `unrlsd.app` Backend & API Developer Reference

> Comprehensive technical documentation of the `unrlsd.app` backend, REST endpoints, R2 direct upload flows, WebSocket sync protocol, authentication model, and `UNRSLD+` client extensions — verified against live `unrlsd.app` production bundles and U+ integration tests.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Authentication, Sessions & Required Headers](#2-authentication-sessions--required-headers)
3. [Client SPA Routes & Deep Links](#3-client-spa-routes--deep-links)
4. [User & Profile Endpoints (`/api/user/*`, `/u/$handle`)](#4-user--profile-endpoints)
5. [Library, Folders & Saved Projects (`/api/library/*`)](#5-library-folders--saved-projects)
6. [Projects (`/api/projects/*`)](#6-projects)
7. [Cover & Artist Image Uploads (3-Step R2 Flow)](#7-cover--artist-image-uploads-3-step-r2-flow)
8. [Multipart Audio Uploads (`/api/songs/upload/multipart`)](#8-multipart-audio-uploads)
9. [Tracks / Songs, Audio Playback & Lyrics (`/api/songs/*`)](#9-tracks--songs-audio-playback--lyrics)
10. [Playlists (`/api/playlists/*`)](#10-playlists)
11. [Share Links (`/api/share/*`), Invites (`/api/invites/*`) & Notes](#11-share-links-invites--notes)
12. [Real-Time Project WebSocket Sync](#12-real-time-project-websocket-sync)
13. [Third-Party Imports (`/api/imports/*`) & Integrations](#13-third-party-imports--integrations)
14. [UNRSLD+ Client Extensions (Folders+ & Folder Sharing v12)](#14-unrlsd-client-extensions-folders--folder-sharing-v12)
15. [Known Backend Quirks & Client Gotchas](#15-known-backend-quirks--client-gotchas)
16. [Examples (cURL & Rust)](#16-examples-curl--rust)

---

## 1. Architecture Overview

- **Origin & Subdomains**:
  - Primary web + API origin: `https://unrlsd.app`
  - Share subdomain: `https://share.unrlsd.app`
  - Admin subdomain: `https://admin.unrlsd.app`
- **Edge & Runtime**: Served behind Cloudflare (`cfEdge` / Cloudflare Workers) with TanStack Start (`/_server` RPCs for SSR route loaders + standard JSON REST routes under `/api/*`).
- **Media Storage & Streaming**:
  - Audio masters, transcoded playback streams, avatars, project covers (static + animated GIF), and artist images are stored in **Cloudflare R2**.
  - Uploads bypass the Worker proxy: the API issues short-lived presigned R2 `PUT` URLs (`uploadUrl` / `partUrls`), the client uploads binary data directly to R2, and then finalizes the record via a follow-up `POST`.
  - Playback returns short-lived presigned audio URLs (`downloadUrl`) via `/api/songs/:id/play`.
- **Upload Limits (Enforced by Client & Server)**:
  - Audio track file: **500 MiB** (`524,288,000` bytes) — accepted formats: `.mp3`, `.wav`, `.flac`, `.m4a`, `.aac`, `.ogg`.
  - Multipart chunk size: **32 MiB** (`33,554,432` bytes), minimum **5 MiB** (`5,242,880` bytes).
  - Project / Playlist cover image or animated `.gif`: **80 MiB** (`83,886,080` bytes).
  - User avatar / Project artist image: **5 MiB** (`5,242,880` bytes).

---

## 2. Authentication, Sessions & Required Headers

### Auth Provider
Authentication is powered by **Better Auth** mounted at `/api/auth`:
- **Google OAuth**: `signIn.social({ provider: "google", callbackURL })`
- **Email Sign-In / Magic Links**: handled via `/api/auth/*`
- **Session Cookies**:
  - Standard HTTPS cookie: `__Secure-better-auth.session_token` (or `better-auth.session_token`)
  - Optional CSRF/state cookies may accompany it when copied from a browser.

### Required HTTP Headers for Non-Browser Clients
Cloudflare Workers / Better Auth enforce browser-consistent request headers for state-changing (`POST`, `PATCH`, `DELETE`) and authenticated routes:

| Header | Recommended Value |
| :--- | :--- |
| `User-Agent` | Standard desktop Chrome/Firefox UA string |
| `Cookie` | `better-auth.session_token=...` / `__Secure-better-auth.session_token=...` |
| `Origin` | `https://unrlsd.app` (required for `POST`/`PATCH`/`DELETE` CSRF validation) |
| `Referer` | `https://unrlsd.app/` |
| `Accept` | `application/json` |

### Verifying Session Status
Call `GET /api/user/me`.
- **`200 OK`**: Valid authenticated session (returns user JSON or `{ user: { ... } }`).
- **`401 Unauthorized`**: Session missing, revoked, or expired. Prompt the user to re-authenticate.

---

## 3. Client SPA Routes & Deep Links

| Route | Purpose |
| :--- | :--- |
| `/` | Landing page / sign-in redirect |
| `/login` | Sign-in view (`?next=...`) |
| `/onboarding` | Initial username (`@handle`) & display name setup |
| `/settings` | Account, profile, playback (`streamLossless`), Discord, Last.fm |
| `/library/` | Authenticated user's library (folders, own/saved/shared projects, playlists) |
| `/library/project/$id` | Owner/collaborator project workspace |
| `/library/playlist/$id` | Editable playlist view |
| `/p/$id` | Public / unlisted project link (canonical share URL: `https://unrlsd.app/p/$id`) |
| `/share/$token` | Private share-link viewer (supports optional password verification) |
| `/u/$handle` | Public creator profile listing their `public` projects |
| `/invite/$token` | Collaborator invitation acceptance page |
| `/import/untitled` | Import a project from `untitled.stream` |
| `/import/samply` | Import a project from `samply.app` |

---

## 4. User & Profile Endpoints

### `GET /api/user/me`
Returns the signed-in user profile and account preferences.

Key response fields (returned either at top-level or nested under `user`):
```json
{
  "id": "usr_...",
  "name": "Display Name",
  "handle": "username",
  "username": "username",
  "email": "user@example.com",
  "image": "/api/user/avatar/...",
  "bio": "Producer / Artist",
  "links": ["https://..."],
  "streamLossless": true,
  "gaplessPlayback": true,
  "storage": {
    "usedBytes": 12345678,
    "limitBytes": 10737418240
  }
}
```

### `PATCH /api/user/me`
Updates profile fields or user settings. Send any subset:
```json
{
  "name": "New Name",
  "handle": "newhandle",
  "bio": "Updated bio",
  "links": ["https://..."],
  "streamLossless": true
}
```

### User Avatar Upload (`5 MiB` max)
Uses the standard 3-step R2 flow:
1. **`POST /api/user/avatar/upload`** -> `{ "fileType": "image/png", "fileName": "avatar.png", "fileSize": 102400 }`
   Returns `{ "uploadUrl", "avatarId", "r2Key", "contentType", "uploadHeaders", "uploadToken" }`.
2. **`PUT <uploadUrl>`** with raw image bytes and `uploadHeaders` (or `"Content-Type": contentType`).
3. **`POST /api/user/avatar`** -> `{ "avatarId", "r2Key", "uploadToken" }`.
- Remove avatar: **`DELETE /api/user/avatar`**.

---

## 5. Library, Folders & Saved Projects

### `GET /api/library/view`
Requires authentication. Returns the user's complete library index:
```json
{
  "folders": [
    {
      "id": "fld_...",
      "name": "Vault",
      "covers": ["/api/projects/.../cover", null],
      "itemCount": 4,
      "playlistCount": 1,
      "createdAt": "2026-..."
    }
  ],
  "projects": [ /* own projects */ ],
  "savedProjects": [ /* other creators' projects saved by user */ ],
  "sharedProjects": [ /* projects shared via invite/collaboration */ ],
  "playlists": [
    {
      "id": "pl_...",
      "title": "Late Night",
      "covers": ["..."],
      "coverUrl": "...",
      "folderId": null
    }
  ]
}
```

> **Note:** Arrays inside `covers` on `folders` and `playlists` may contain `null` elements when items inside lack cover art. Always filter out nulls before rendering.

### `POST /api/library/folders`
Creates a new server-side folder containing initial items:
```json
{
  "name": "New folder",
  "items": [
    { "type": "project", "id": "proj_..." },
    { "type": "playlist", "id": "pl_..." }
  ]
}
```
Response: `{ "folder": { "id": "fld_...", "name": "New folder", ... } }`.

### `PATCH /api/library/folders/:folderId`
Renames an existing folder:
```json
{ "name": "Renamed Folder" }
```

### `POST /api/library/folders/assign`
Moves projects and/or playlists into `folderId`, or pass `"folderId": null` to remove them from their current folder (unassigning all items from a folder automatically removes empty folders on the backend):
```json
{
  "projectIds": ["proj_..."],
  "playlistIds": ["pl_..."],
  "folderId": "fld_..."
}
```

### `POST / DELETE /api/library/saved-projects`
Saves or unsaves someone else's public/unlisted project to the user's library:
```json
{ "projectId": "proj_..." }
```

---

## 6. Projects

### `POST /api/projects`
Creates a new empty project owned by the signed-in user:
```json
{ "title": "My Tape" }
```
Response: `{ "id": "proj_...", ... }`.

### `GET /api/projects/:id/view`
Returns project metadata and ordered track list. Works **unauthenticated** for `"public"` and `"unlisted"` projects, and authenticated for `"private"` / collaborator projects.
```json
{
  "project": {
    "id": "proj_...",
    "title": "Project Title",
    "artistName": "Artist",
    "coverUrl": "...",
    "coverThumb": null,
    "visibility": "public",
    "allowDownloads": true,
    "lastfmMuted": false,
    "introEnabled": false,
    "showTrackArtists": false,
    "discsEnabled": false,
    "viewV2": true,
    "releaseDate": "2026-01-01",
    "version": 12
  },
  "tracks": [
    {
      "id": "song_...",
      "title": "Track 1",
      "artistLine": "Feature Artist",
      "duration": 184,
      "trackNumber": 1,
      "discNumber": 1,
      "explicit": false,
      "waveform": "...",
      "waveformStatus": "ready",
      "hasLyrics": true,
      "tags": ["demo"],
      "note": "v3 mix",
      "createdAt": "..."
    }
  ],
  "isOwner": true,
  "artistHandle": "handle",
  "artistAvatar": "...",
  "playUrlTtl": 1800,
  "viewerId": "usr_...",
  "sync": {
    "url": "wss://...",
    "token": "..."
  }
}
```
> Calling `POST /api/projects/:id/view` (empty body) records a project view analytics event.

### `PATCH /api/projects/:id`
Updates project settings, metadata, or cover color palette. Send only modified fields:
```json
{
  "title": "New Title",
  "artistName": "Artist Name",
  "releaseDate": "2026-06-01",
  "visibility": "unlisted",
  "allowDownloads": true,
  "lastfmMuted": false,
  "introEnabled": false,
  "showTrackArtists": true,
  "discsEnabled": false,
  "viewV2": true,
  "palette": { ... },
  "coverColor": "#1a2b3c",
  "coverSeed": "#1a2b3c",
  "coverSwatches": ["#1a2b3c", "..."]
}
```
Valid `visibility` values: `"private"`, `"unlisted"`, `"public"`. Response includes `{ "version": <number> }`.

### `DELETE /api/projects/:id`
Permanently deletes an owned project and its tracks.

### `POST /api/projects/:id/reorder`
Persists track ordering (and optional disc splits):
- Single disc: `{ "trackIds": ["song_a", "song_b", ...] }`
- Multi-disc (`discsEnabled: true`): `{ "discs": [["song_a"], ["song_b"]], "discTitles": ["Disc 1", "Disc 2"] }`

### `DELETE /api/projects/:id/tracks`
Batch-deletes multiple tracks from a project:
```json
{ "trackIds": ["song_1", "song_2"] }
```

### Bulk Downloads & Cover Bytes
- `GET /api/projects/:id/download-tagged` — streams a `.zip` with ID3/metadata tags and embedded cover art.
- `GET /api/projects/:id/download-zip` — streams a `.zip` of original uploaded audio files.
- `GET /api/projects/:id/cover/bytes` — fetches raw cover image bytes directly from same-origin (avoids R2 CORS issues for palette extraction).

---

## 7. Cover & Artist Image Uploads (3-Step R2 Flow)

Both project covers (`/api/projects/:id/cover`, max **80 MiB**, supports static images and animated `.gif`) and playlist covers (`/api/playlists/:id/cover`, max **80 MiB**) follow this exact 3-step sequence:

1. **Request Presigned Upload Target**:
   `POST /api/projects/:id/cover/upload`
   ```json
   {
     "fileType": "image/png",
     "fileName": "cover.png",
     "fileSize": 412000
   }
   ```
   Response:
   ```json
   {
     "uploadUrl": "https://...r2.cloudflarestorage.com/...",
     "coverId": "cov_...",
     "r2Key": "covers/...",
     "contentType": "image/png",
     "uploadHeaders": { "Content-Type": "image/png" },
     "uploadToken": "..."
   }
   ```
2. **Upload Raw Bytes to R2**:
   `PUT <uploadUrl>` with raw file body and `uploadHeaders` (fallback `"Content-Type": contentType`).
3. **Commit Cover Record**:
   `POST /api/projects/:id/cover`
   ```json
   {
     "coverId": "cov_...",
     "r2Key": "covers/...",
     "uploadToken": "...",
     "fileName": "cover.png",
     "fileSize": 412000,
     "coverColor": "#16161a",
     "coverThumb": null,
     "coverSwatches": null
   }
   ```
- **Remove Cover**: `DELETE /api/projects/:id/cover`.

### Artist Image (`/api/projects/:id/artist-image`, max `5 MiB`)
Identical 3-step flow:
1. `POST /api/projects/:id/artist-image/upload` with `{ "fileName", "fileSize" }` -> `{ uploadUrl, imageId, r2Key, contentType, uploadHeaders, uploadToken }`.
2. `PUT <uploadUrl>`.
3. `POST /api/projects/:id/artist-image` with `{ imageId, r2Key, uploadToken }`.
- Remove: `DELETE /api/projects/:id/artist-image`.

---

## 8. Multipart Audio Uploads

All audio tracks upload via **`POST /api/songs/upload/multipart`** using a JSON `action` state machine backed by R2 S3 Multipart Uploads (`32 MiB` chunk size, max `500 MiB`):

1. **`init`**:
   ```json
   {
     "action": "init",
     "fileName": "track_01.wav",
     "fileSize": 45000000,
     "contentType": "audio/wav",
     "projectId": "proj_...",
     "title": "Track 01",
     "duration": 215,
     "orderIndex": 0
   }
   ```
   Response:
   ```json
   {
     "uploadId": "up_...",
     "r2UploadId": "...",
     "r2Key": "songs/...",
     "partUrls": [
       { "partNumber": 1, "url": "https://...r2.cloudflarestorage.com/..." },
       { "partNumber": 2, "url": "https://...r2.cloudflarestorage.com/..." }
     ]
   }
   ```
2. **Upload Parts to R2**:
   For each chunk `[ (partNumber - 1) * 32 MiB .. min(partNumber * 32 MiB, fileSize) ]`:
   `PUT <url>` with raw slice bytes (recommended concurrency: 4 parts in parallel, 3 retries on failure).
   **Capture the `ETag` response header** for every uploaded part.
3. **`sign` (Resume Optional)**:
   If an upload resumes and presigned URLs expired:
   `{ "action": "sign", "uploadId": "...", "r2UploadId": "...", "partNumbers": [2, 3] }`
   Returns `{ "urls": [{ "partNumber": 2, "url": "..." }] }`. Status `400`/`404`/`410` means the multipart session expired and must be re-initiated.
4. **`complete`**:
   ```json
   {
     "action": "complete",
     "uploadId": "...",
     "r2UploadId": "...",
     "parts": [
       { "PartNumber": 1, "ETag": "\"abc...\"" },
       { "PartNumber": 2, "ETag": "\"def...\"" }
     ]
   }
   ```
   Response: `{ "id": "song_..." }`.
5. **`abort` (On Failure/Cancel)**:
   `{ "action": "abort", "uploadId": "...", "r2UploadId": "..." }`.

---

## 9. Tracks / Songs, Audio Playback & Lyrics

### `GET /api/songs/:id/play`
Resolves a playable audio URL for a track.

**Query Parameters**:
- `prefetch=1` — **Required** on GET so prefetching does not inflate play counts; prevents empty/blocked audio responses on current `unrlsd.app` deployments.
- `source=original` — Requests original master uploaded audio (when `streamLossless` is enabled). Falls back automatically on client error if codec is unsupported by decoder.
- `share=<token>` — Share link authorization token when playing from `/share/$token`.

Response:
```json
{
  "downloadUrl": "https://...presigned-audio...",
  "waveform": "...",
  "expiresIn": 1800,
  "duration": 184.5,
  "fileName": "track.mp3"
}
```
> **Important:** The audio URL field returned by `unrlsd.app` is named `downloadUrl` (not `url` or `streamUrl`).

### `POST /api/songs/:id/play`
Records a play increment (`?share=<token>` optional). Sent with keepalive once playback actually starts.

### `GET /api/songs/:id/download`
Returns `{ "downloadUrl": "https://...", "fileName": "Track Name.wav" }` when `allowDownloads` is permitted.

### `PATCH /api/songs/:id`
Updates track metadata. Send any combination of:
```json
{
  "title": "New Track Title",
  "artistLine": "Main Artist ft. Guest",
  "explicit": true,
  "tags": ["demo", "v2"],
  "note": "Mixed with +2dB sub"
}
```

### `DELETE /api/songs/:id`
Deletes a single track from its project.

### `GET /api/songs/:id/lyrics`
- **Structured JSON** (`GET /api/songs/:id/lyrics[?share=<token>]`):
  ```json
  {
    "status": "ready",
    "language": "en",
    "canExport": true,
    "cues": [
      {
        "text": "line text",
        "startMs": 0,
        "endMs": 3200,
        "words": [{ "text": "line", "startMs": 0, "endMs": 450 }]
      }
    ]
  }
  ```
- **Word-Timed LRC Export** (`GET /api/songs/:id/lyrics?format=lrc&words=1[&share=<token>]`):
  Returns plain text LRC with enhanced `<mm:ss.xx>` word timestamps or JSON wrapper containing `lrc`/`lyrics`.

### `PATCH /api/songs/:id/lyrics`
Saves edited lyric cues:
```json
{
  "cues": [
    { "text": "first line", "startMs": 0, "endMs": 3200, "words": [] }
  ]
}
```

---

## 10. Playlists

- **`GET /api/playlists[?projectId=... | ?songIds=id1,id2]`** — lists the user's playlists `{ "playlists": [{ id, title, coverUrl, covers, trackCount }] }`.
- **`POST /api/playlists`** — creates a playlist: `{ "title": "Favorites", "songIds": ["song_..."] }` (or omit `songIds` for empty) -> `{ "playlist": { "id": "pl_...", ... } }`.
- **`GET /api/playlists/:id/view`** — fetches playlist metadata & tracks (tracks typically wrap `{ "song": {...}, "project": { "id", "title", "coverUrl", "artistName", "editable": bool } }`); `POST` increments view count.
- **`PATCH /api/playlists/:id`** — updates `{ "title": "...", "description": "...", "palette": {...}, "coverColor": "...", "coverSeed": "...", "coverSwatches": [...] }`.
- **`DELETE /api/playlists/:id`** — deletes the playlist.
- **`POST /api/playlists/:id/items`** — adds tracks: `{ "songIds": ["song_1", ...] }` -> `{ "added": 1, "requested": 1 }`.
- **`DELETE /api/playlists/:id/items`** — removes tracks: `{ "songIds": ["song_1", ...] }`.
- **`POST /api/playlists/:id/reorder`** — reorders tracks: `{ "trackIds": ["song_1", ...] }`.
- **Playlist Cover Upload**: identical 3-step R2 flow at `/api/playlists/:id/cover/upload`, `/api/playlists/:id/cover` (`POST` & `DELETE`), and `/api/playlists/:id/cover/bytes`.

---

## 11. Share Links, Invites & Notes

### Private Share Links (`/api/share/:token/*`)
- `GET /api/share/:token/view` — returns `{ "state": "ok" | "password_required" | "notfound", "project": {...}, "tracks": [...], "playUrlTtl": ... }`. `POST` logs a view.
- `POST /api/share/:token/verify` — unlocks password-protected share links: `{ "password": "..." }`.

### Project Collaboration & Notes
- `POST /api/projects/:id/notes` — adds a project note: `{ "body": "..." }`.
- `DELETE /api/projects/:id/notes` — removes a note: `{ "id": "note_..." }`.
- `GET /api/projects/:id/invites` -> `{ "invites": [...] }`; `POST` creates an invite link (`{ id, path, ... }`); `DELETE` revokes `{ "inviteId": "..." }`.
- `DELETE /api/projects/:id/members` -> `{ "userId": "..." }` removes a collaborator (or self-leaves).
- `GET /api/invites/:token` inspects an invite (`alreadyMember`, `projectId`, ...); `POST` accepts and returns `{ "projectId": "..." }`.
- `GET /api/projects/:id/activity[?before=<cursor>]` -> `{ "entries": [...], "nextCursor": "..." }`.

---

## 12. Real-Time Project WebSocket Sync

`GET /api/projects/:id/view` returns `sync: { url, token }` when collaborative/live sync is enabled.
- Connect via `WebSocket`: `<sync.url>?t=<encodeURIComponent(sync.token)>`.
- Send `"ping"` text heartbeat periodically while connected.
- Server JSON frames:
  - `{ "type": "presence", "users": [{ "id": "...", ... }] }` — active viewers/collaborators.
  - `{ "type": "change", "version": 15 }` — project/tracks modified; refetch `/api/projects/:id/view` if `version > localVersion`.
  - `{ "type": "deleted" }` — project was deleted or access revoked.

---

## 13. Third-Party Imports & Integrations

### Untitled & Samply Importers (`/api/imports/*`)
Supported `{source}` values: `"untitled"` (`untitled.stream/library/project/...`) and `"samply"` (`samply.app/p/...`).
1. **Preview**:
   `POST /api/imports/{source}` with `{ "action": "preview", "url": "https://..." }`
   Returns `{ "sourceUrl", "title", "artistName", "coverUrl", ... }`.
2. **Cover Prep (Optional)**:
   `POST /api/imports/cover` with `{ "source": "...", "url": "..." }` returns cover image blob for local palette extraction.
3. **Start Import**:
   `POST /api/imports/{source}` with `{ "action": "import", "url": sourceUrl, "coverColor": ..., "coverThumb": ..., "coverSwatches": ... }`
   Returns `{ "importId": "imp_...", "projectId": "proj_..." }`.
4. **Poll Status**:
   `GET /api/imports/{source}/{importId}` every ~1.5s until `status` is `"complete"`, `"partial"`, or `"error"` (reports `completedTracks`, `totalTracks`, `failedTracks`, `coverStatus`).

### Discord & Last.fm Account Bridges
- `GET / PATCH / DELETE /api/discord/account`, `/api/discord/connect`
- `GET / PATCH / DELETE /api/lastfm/account`, `/api/lastfm/connect`, `POST /api/lastfm/now-playing`, `POST /api/lastfm/scrobble`

---

## 14. UNRSLD+ Client Extensions (Folders+ & Folder Sharing v12)

Desktop **U+** preserves full 1:1 compatibility with the **UNRSLD+ (v12)** userscript schema stored locally (`uplus_store.json`):
- **Folders+**: Adds arbitrary parent-child nesting (`folders_plus.tree: Map<childFolderId, parentFolderId>`), local folder rename overrides, and 2×2 recursive cover mosaics on top of flat server folders from `/api/library/view`.
- **Folder Sharing v12**:
  - Share string format: `@<handle>/<custom_slug>#1.<base64url(raw_deflate(utf8_json))>` (with legacy fallback prefixes recognized on decode).
  - Compact JSON payload keys:
    `{ "v": 1, "c": "<slug>", "u": [handle, name, avatar], "r": [folderName, [[projectId, title, artist, coverUrl], ...], [/* recursive child nodes */]] }`
  - Redeemed folders hydrate live tracklists via `GET /api/projects/:id/view` on the recipient's client without modifying the owner's library tree. (Any `"private"` projects inside a shared tree must be flipped to `"unlisted"` or `"public"` via `PATCH /api/projects/:id` so recipients can play them.)

---

## 15. Known Backend Quirks & Client Gotchas

1. **`downloadUrl` Field Name**: `/api/songs/:id/play` returns the streamable audio URL in `downloadUrl`, not `url` or `streamUrl`.
2. **`?prefetch=1` Query Parameter**: Always include `?prefetch=1` on `GET /api/songs/:id/play`; omitting it can return errors or fail stream resolution on current edge handlers.
3. **Inline `data:` URLs in `coverThumb`**: Some project responses emit massive base64 `data:` strings in `coverThumb`; ignore `data:` URIs when selecting thumbnail URLs and use `coverUrl` directly.
4. **Nullable Entries inside `covers` Arrays**: Both folder and playlist `covers` arrays frequently contain `null` slots alongside URL strings. Deserialize with a null-filtering helper.
5. **`isOwner` vs `isOwn`**: `/api/projects/:id/view` returns `isOwner` (and/or `isOwn`); check both. Also `tracks[].artistLine` overrides `project.artistName` per track, while creator handles often live in `artistHandle` or `creator.username`.
6. **Animated GIFs & Non-Square Cover Aspect Ratios**: Creators frequently upload animated `.gif` covers and wide/portrait artwork as project covers. API responses do **not** report actual image `width`/`height` dimensions, so native clients should measure the decoded image/texture dimensions and render with `object-fit: cover` center-cropping rather than assuming 1:1 aspect ratios.
7. **Empty Folders Auto-Delete**: Assigning the last item out of a server folder via `POST /api/library/folders/assign` with `"folderId": null` automatically deletes that empty folder on the server.
8. **CORS / Origin Checks**: Always include `Origin: https://unrlsd.app` and `Referer: https://unrlsd.app/` on mutations (`POST`/`PATCH`/`DELETE`), or Cloudflare Workers may return `403`.

---

## 16. Examples (cURL & Rust)

### Resolve & Stream a Public Project + Song in cURL
```bash
# 1. Fetch public project tracks
curl -sS "https://unrlsd.app/api/projects/wS0_R2o7Y_M53s8y7-iQ2/view" \
  -H "Accept: application/json"

# 2. Resolve audio playback URL
curl -sS "https://unrlsd.app/api/songs/<SONG_ID>/play?prefetch=1" \
  -H "Accept: application/json"

# 3. Fetch word-timed LRC lyrics
curl -sS "https://unrlsd.app/api/songs/<SONG_ID>/lyrics?format=lrc&words=1"
```

### Create Project & Upload Track in Rust (`UnrlsdClient`)
```rust
let project_id = client.create_project("Late Night Demos").await?;
client.update_project(&project_id, &ProjectPatch {
    visibility: Some("unlisted".into()),
    allow_downloads: Some(true),
    ..Default::default()
}).await?;
let song_id = client.upload_track_file(
    &project_id,
    Path::new("master.wav"),
    Some("Track 01"),
    Some(0),
).await?;
client.upload_cover_file(&project_id, false, Path::new("cover.gif")).await?;
```
