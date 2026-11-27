# Decisions

Why the Scribe Exchange Protocol is the way it is. One numbered entry per decision; later entries build on earlier ones. Plain words; the jargon term is given with its explanation the first time.

## D1. Format: prose for people, schemas for machines
`spec/*.md` is the prose. `schemas/*.json` (JSON Schema: a file describing the exact shape of a JSON object) is the machine source of truth; when prose and schema disagree, the schema wins. `examples/*.json` are checked against the schemas in CI. `openapi.yaml` is generated from schemas plus the endpoint list. *Open:* whether the endpoint list is Markdown only or also a small YAML so OpenAPI can be generated fully.

## D2. Vendor-neutral, field-neutral, implementation-neutral
The spec describes a *client* and a *scribe service*. Lipi is the reference implementation, one of many. The base stays general across fields (healthcare, law, government) and vendors; fields are served by **profiles** (D14).

## D3. Licence
Apache-2.0 for prose and schemas alike: one licence, its patent clause reassures implementers, and schema files can be copied into client code. The protocol is published openly as prior art.

## D4. Major version in the path, minor pinned by header
`/v1/…`. Within a major only additive changes: new optional fields, endpoints, values in open lists. Closed lists (statuses, error codes) stay fixed within a major. An optional `Scribe-Exchange-Version: 1.2` request header pins a minor; every response carries the minor used. Deprecation: announce in discovery, warn with `Scribe-Exchange-Deprecated` / `-Sunset` headers for 6 months, remove after 12.

## D5. Header names are product-prefixed
`Scribe-Exchange-*`, following RFC 6648 and current practice. A profile prefixes its own headers with its own name.

## D6. Open lists and closed lists
"Open" means a service may add values and clients must ignore unknown ones (source kinds, document forms, export formats, delivery modes). "Closed" means only the listed values exist in this major (statuses, error codes, warning codes). This is what makes minors safe.

## D7. Authentication is optional, and standardised when present
A service MAY require authentication; discovery says so (`auth: null` or an object). When required, the protocol says two things: send a bearer token in `Authorization`; discovery names the OpenID Connect / OAuth 2 authorization server(s) that issue tokens (`auth.authorization_servers`, as the Model Context Protocol does). People use authorization code + PKCE; servers use client credentials. Everything else (login screens, passwords, cookies, API keys, roles, who may see what, settings, admin, audit) is implementation. A deployment that wants auth but has no identity system needs an implementation that ships a built-in authorization server; one that wants none sets `auth: null`.

## D8. Discovery declares capabilities
`/.well-known/scribe-exchange`. Models are listed as the deployer's enabled models in two lists, `stt` (speech-to-text) and `structuring`, with ids opaque to clients. Document forms (`markdown`, `json`, …), export formats, delivery modes, source kinds and limits are all declared here. A service produces at least one of the forms it declares for every document.

## D9. Sessions are folders; inputs are sources
A session is `active | archived` and stays active until archived; archiving is `PATCH` with `status: archived`, the same call that replaces `metadata`. Once archived, everything in it is read-only. Everything put in is a **source** with a `kind` from an open list; v0.1 defines `audio`, `text`, `file`, `reference`. Only `audio` has a lifecycle (`created → recording → processing → success | failed | cancelled`); others are `ready | failed`. Any number of sources, any time while active; a second recording is a second audio source. Sources are immutable, so a document's record of which sources it used stays true. A `text` source carries its text; a `file` source carries a URL for its bytes. What a service does with a text/file/reference when writing is implementation.

## D10. Audio lifecycle
Chunks are numbered from 0 and sent to a URL the service hands out (`transport`); the client uses the URL as given. The protocol fixes no upload path. Two transport kinds: `put` (under the service's API, every service offers it) and `post-form` (straight to an object store, a service's option); the client lists what it can handle and the service picks. Under `put` the upload response is the chunk object; under `post-form` it is the store's. `end` is the one call after the bytes, for every transport, and its `gaps` answer is how the client learns what arrived. The audio format is fixed on the source at creation and carried on every upload as `Content-Type`. `end` carries an optional `chunks_total`; the service answers with what it has and the gaps; the client fills gaps and ends again. The service ends a recording itself at the maximum length or after inactivity and processes what it has, with a warning; a recording that received no audio is `cancelled` (`no_audio`). Two models are chosen separately: `stt_model` on the audio source, the structuring model on the document.

## D11. One status vocabulary
`success | failed` for things that run (audio sources, documents, jobs); `cancelled` for a recording with no result; `ready` for sources that need no work; `active | archived` for sessions. Problems that did not stop a thing are carried as `warnings[]`.

## D12. Documents: current content and a revision number
A document is text the client saved in a session, in one format, with a `revision` that rises on every save. Save sends `If-Match: <revision>`; a stale one gets `409` with the current document and the client decides; `If-Match: *` skips the check. The service keeps the current content only.

## D13. Deletion of a session is required
Every compliant service can delete a session and everything in it (sources, audio, chunk texts, transcripts, documents), synchronously from the client's view (`204`, then `404`). Deletion reaches the service's own store only: not copies the client took, not what the service sent to its model providers, not references from other sessions. Deleting people is the implementation's job.

## D14. Profiles add to the base
A profile is a named extension for one field: optional fields on base objects, extra objects and routes under `/v1/profiles/{name}/`, template packs with strict output schemas. Base objects stay as they are. Discovery lists installed profiles.

## D15. Home
The protocol has its own repository from the start, separate from any implementation, so that its independence is visible and others can work on it without pulling a server. Implementations pin it by tag.

## D16. No job object
Everything that takes time either carries its own status (an audio source) or streams its result (generation), so the client never needs a separate ticket to poll. Push notifications (webhooks and the like) are an implementation feature.

## D17. Transcript: chunk texts while recording, one text at the end
Each uploaded chunk gets its own text object as soon as it is transcribed, read by index; it is immutable once done, so it can be a small object in any store. When the source completes, the service writes the whole transcript once as plain text. No segment list and no paging in v0.1; speaker turns and finer timing can be added as fields later. The transcript's `duration_ms` is the length of the audio transcribed, or `null` when the service does not know it. Timestamps on a chunk: `audio_offset_ms` is position on the audio timeline (from the bytes, no clock); `received_at` is when the bytes reached the service's storage (service clock); `recorded_at` is the client's own clock, sent with `end`, stored as given.

## D18. Templates are instructions plus an output format
A template is `instructions` (plain language), an `output_format` from discovery's open list (`markdown`, `json`, `text`, `html`), and for `json` an optional `output_json_schema` the output must satisfy. Immutable. Sections, output language and the like live in the instructions; fields for them can be added later.

## D19. Generation is a streamed call; documents are saved text
`POST /v1/sessions/{id}/generate` takes a template, optionally a model and a subset of sources, and streams the output (`started`, `delta`*, `done` | `error`). Nothing is stored; a lost stream is called again. What the client wants kept it saves as a document. The two are independent, so the protocol has no job object for generation, no export, and one format per document.

## D20. One error shape, a closed code list
Every error is `{ "error": { "code", "message", "details"? } }`; the client branches on `code`, the HTTP status is for the plumbing. The code list is closed and indexed in chapter 11; a new code is a new minor. `404` covers both "does not exist" and "not visible to you".
