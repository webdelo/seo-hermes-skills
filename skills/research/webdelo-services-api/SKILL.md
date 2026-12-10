---
name: webdelo-services-api
description: Use when editing Webdelo service pages via API v2.
version: 0.1.0
author: Spara Daniil, Hermes Agent
license: Proprietary
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [webdelo, services, api, hmac, publishing]
    related_skills: [webdelo-pages-api]
---

# Webdelo Services API v2

Use this skill for CMS service pages only. It complements `webdelo-pages-api`, whose v1 page contract and HMAC scheme are incompatible. Treat the supplied `service-api-v2.yaml` as the operational contract; do not use frozen `/api/v1/services`.

## When to Use

- Export, narrowly edit, validate, preview, publish, or roll back a Webdelo service.
- Upload media or scoped CSS/JS required by a `custom-block`.
- Do not use for ordinary CMS pages, cases, or an unapproved bulk rewrite.

## Prerequisites

- Obtain explicit approval for each named service and the requested sections; a content draft alone is not publication approval.
- Base path is `https://<approved-host>/api/v2/services`. Use the selected host consistently: the HMAC binds the host. `webdelo.ru` is not served.
- The personal API token must have `services` scope. Read the public key ID and secret from a private active-profile environment or credential store; never print, save, commit, or paste them into an API payload. The key ID has form `wdk_` plus 16 lowercase alphanumeric characters.
- Before every write, use the fresh v2 `GET /manifest`; it is the source of truth for supported block types, fields, tokens and limits. For links, call `GET /link-targets` for each target locale/domain and use only returned URLs.

## Signed Requests

Every request is unique and signed with the personal token secret:

```text
v2\n{METHOD}\n{host}\n{path}\n{canonical query}\n{timestamp}\n{key_id}\n{body hash}
```

Use lower-case hex HMAC-SHA256. Send `timestamp`, `key_id`, `nonce`, and `signature` in the query string only. Generate a cryptographically random nonce for every request, including GET. Keep timestamp within 60 seconds.

- Canonical query: omit `signature`; URL-decode names/values (`+` is space), RFC-3986 encode them, stable-sort by encoded name while preserving duplicate-name order, then join as `name=value` with `&`.
- For JSON or an empty body, body hash is SHA-256 of raw bytes (empty string for no body). Serialize JSON once, sign those exact bytes, and transmit them unchanged.
- For multipart, use SHA-256 of `F + "\n" + U`: form pairs and file-field/content-sha256 pairs RFC-3986 encoded, name-sorted, and joined with `&`.
- Never retry an already-signed request. A signature is single-use; regenerate timestamp, nonce, query canonicalization and signature for every retry.

## Procedure

1. **Discover and back up.** Call signed `GET /manifest`, `GET /link-targets`, then `GET /{service_id}` (limit `sections[]` to the requested change where useful). Preserve the exact export locally only in a private temporary workspace. Completion: service ID, slug, current block IDs/positions, locale trees, status, allowed block contract and target links are known.
2. **Prepare a minimal import.** Start from that export. For existing services use `PUT /{service_id}` with `update_mode: "partial"` by default and select only changed sections. In partial blocks, retain each addressed `block_id` or unambiguous `position` within its locale and stack. Never use `full` unless the user explicitly approved a full replacement.
3. **Validate content.** Use only manifest block types/fields; no base64 data URIs, inline `<script>`/`<style>`, event handlers or `javascript:` URLs. Do not alter slug on PUT. Do not use `status.public` or `auto_publish`; imports may only write `hidden`/`moderation` and public release is separate.
4. **Handle media and custom blocks first.** Upload images through `POST /{service_id}/media` and use returned absolute URLs. For `custom-block`, first upload its CSS/JS via `POST /{service_id}/assets`, or use a permitted shared-library asset. CSS must remain properly scoped; JS must satisfy the module contract. Insert only returned asset URLs. A script still requires a human admin confirmation before public release; `data.js_reviewed` and `force` cannot bypass it.
5. **Write once.** Send signed `PUT /{service_id}` with the approved envelope, selected `sections`, and explicit `update_mode`. For a published service, expect `202` draft rather than a live mutation; keep returned `preview_urls`. Completion: response has expected service ID, imported sections, no unexpected skipped fields or warnings, and explicit moderation map if supplied.
6. **Read back.** Export the same changed sections with a newly signed GET and compare only approved JSON paths. Verify title/meta/block data/media URLs and absence of unapproved edits. Treat non-empty `warnings` as unresolved until investigated.
7. **Release only with explicit approval.** Use `POST /{service_id}/publish` for exactly requested locales or explicit domain→locale `public` status map. If a draft exists, check it first and resolve `DRAFT_STALE`/`DRAFT_CHANGED` rather than overwriting silently. If CSS/JS is present, ensure human JS review is completed. Read back the exported service and check the returned release status before reporting it public.

## Release and Draft Rules

- Imports land in Moderation. For already published records, a PUT that does not itself specify visibility becomes a server-side draft and does not change the public page.
- Preview URLs are signed and temporary. Do not state that a moderation page is publicly available.
- `force` may bypass reported smoke/browser failures only; it never bypasses `JS_NOT_REVIEWED`.
- `POST /{service_id}/rollback` only changes visibility to `moderation` or `hidden`; it does not restore prior content.

## Pitfalls

- The v1 Pages API signature (`timestamp:locale:slug`) and service API v2 signature are incompatible.
- HMAC host binding means a request signed for `webdelo.de` fails on `webdelo.com`; construct, sign and send for one exact host.
- Never infer links or block schemas: consult manifest and link targets immediately before editing.
- Do not upload a service-owned asset before service creation. For a new service, use shared assets or create the service, upload assets, then PUT custom blocks.
- `full` updates may erase manual changes. Fresh export and minimal partial patches are mandatory for existing services.
- A 2xx write is insufficient; read back the exact service sections before claiming success.

## Verification

- Fresh manifest, link targets and pre-edit service export obtained.
- Each signed request used a fresh nonce and was signed over the exact sent body and host.
- Response warnings/skipped sections reviewed; service ID, update mode and status match approval.
- Fresh export confirms every requested path and excludes unrelated changes.
- Publication, if requested, is separately confirmed by release response and readback.
