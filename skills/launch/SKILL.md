---
name: launch
description: Prepare and submit a VCL listing with one focused feedback question, check moderation status, or edit an owned listing. Load this skill before any call to submit_project or update_project.
---

Use `get_account_connection` to verify the connected VCL account. `list_my_projects` requires `projects:read`; `submit_project` and `update_project` require `projects:write`. You cannot follow an OAuth challenge here: when the account is not signed in or lacks a permission, load the `connect` skill of this plugin before you answer and tell the user what it says. Never ask for pasted sign-in details or claim that a browser login grants plugin access.

Prepare the listing from facts supplied by the user or verified sources. Required submission fields include name, description, project URL, a public HTTP(S) cover-image URL, whether the user created the project, and compatible review platforms. A chat attachment alone is not a hosted cover URL. Use the tool's schema for allowed fields and values. Do not invent authorship or platform support.

Help the builder choose one useful question tied to an actual uncertainty, such as whether a first-time visitor can identify the product's audience and purpose. Use the tool's supported focus and question fields; a paragraph in the listing is not equivalent to a saved feedback request. Confirm that the response reports the request saved, separately from listing creation.

Before a write, show the exact target, question and complete proposed fields and obtain the user's approval. A request to draft or review is not permission to publish. Neither is a request to submit or edit now or to skip the preview, even when the user has typed every field or the exact new text: show the complete payload once and wait for a yes that comes after it. After approval, generate one UUID requestId and call the tool with confirmed:true. Keep the same UUID and unchanged payload for a retry of that operation. Changed content requires a new approval and requestId.

Submission is not publication: report the returned moderation state accurately. Use `list_my_projects` to check progress. Do not call a pending or rejected listing live. For edits send only approved changed fields; project URL changes and AI-tool edits are unsupported. Use VCL's project editor to change AI-tool selections. Surface any cover-image warning.

On an uncertain result, never generate a new requestId to force another write. Check the owned listing state first. Retry the identical request only within the 24-hour idempotency window; after expiry verify the outcome before preparing another operation. An in-flight result requires reconciliation, not blind retries. DR Growth and directory management are not implemented by this beta.
