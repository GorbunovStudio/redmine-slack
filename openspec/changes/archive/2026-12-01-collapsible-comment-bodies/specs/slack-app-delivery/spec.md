## MODIFIED Requirements

### Requirement: Customized JSON Web API posts
The plugin SHALL post every message to `chat.postMessage` using JSON and a Bearer bot token. It MUST preserve composed text, attachments, username, configured icon, and event-specific icon precedence for channel and DM messages, omit `link_names`, send `unfurl_links: false` and `unfurl_media: false` so Slack shows no link previews, and treat JSON boolean `ok: true`, not the HTTP status alone, as success.

#### Scenario: Customized post succeeds
- **WHEN** a delivery job sends a composed channel or DM message and Slack returns a successful response with `ok: true`
- **THEN** the destination is its conversation ID and attachments are a JSON array, not a webhook form payload
- **AND** username and icon customization are retained, with the event emoji overriding the configured icon as before
- **AND** the token occurs only in the Authorization header, never job arguments or URLs
- **AND** the request sets `unfurl_links` and `unfurl_media` to `false`, so no link preview is shown

#### Scenario: Successful HTTP status contains a Slack rejection
- **WHEN** Slack returns a successful HTTP status with `ok: false` and `invalid_auth`
- **THEN** the message is rejected and logged by code rather than counted as delivered

#### Scenario: Legacy endpoint cannot be used as a fallback
- **WHEN** a legacy webhook setting or project Slack URL remains stored but the token is absent
- **THEN** no webhook or Slack API request is made and no new delivery job is queued

### Requirement: Upload stages reuse existing delivery failure policy
Upload URL acquisition, raw upload, and completion SHALL use the existing rate-limit and failure classification. Every retry SHALL restart the entire delivery, including the comment message, without persisted upload state. The existing "Permanent failures do not leak secrets" requirement SHALL also apply to upload requests.

#### Scenario: Rate limit at any upload stage
- **WHEN** any upload stage returns a rate limit with a usable `Retry-After`
- **THEN** the same job is rescheduled using that interval without blocking the worker
- **AND** the next execution restarts URL acquisition for all still-deliverable images

#### Scenario: API failures use the existing classification without text substitution
- **WHEN** URL acquisition or raw upload fails
- **THEN** transient failures, including unusable rate-limit headers, follow the existing bounded retry policy and permanent failures drop under the existing classification
- **AND** no comment message has been posted by that attempt

#### Scenario: Failure while sharing the images
- **WHEN** completion fails after the comment message was posted
- **THEN** the existing classification applies, and a retry posts the comment message again

#### Scenario: Raw upload is judged by HTTP status only
- **WHEN** the raw upload endpoint responds or its transport fails
- **THEN** a successful HTTP status is accepted even with a non-JSON body, without requiring a Slack API envelope
- **AND** after existing rate-limit handling, server-error HTTP statuses and transport failures are transient and other unsuccessful HTTP statuses drop

## REMOVED Requirements

### Requirement: Comment images share the rendered comment message
**Reason**: The upload API cannot carry the message attachment that holds the collapsible comment body.
**Migration**: Replaced by "Comment images are a thread reply to the comment message".

## ADDED Requirements

### Requirement: Comment images are a thread reply to the comment message
A comment with deliverable images SHALL upload them before posting, post the comment message through `chat.postMessage`, then complete the upload with `channel_id`, the posted message `ts` as `thread_ts`, the uploaded file IDs, and username/icon customization, without `initial_comment`. Completion `ok: true` SHALL mean success.

#### Scenario: Upload images under the comment
- **WHEN** a comment job has deliverable images
- **THEN** each image obtains an upload URL with form-encoded `filename` and byte `length`, then sends raw file bytes to that URL, before the comment message is posted
- **AND** one `files.completeUploadExternal` call shares all uploaded IDs in the comment message's thread with username and the selected `icon_url` or `icon_emoji`
- **AND** authenticated Slack API calls use the Bearer token but the raw upload request does not carry that token
