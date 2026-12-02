# Proposal

## Why

A message that mentions several issues gets one combined preview reply with an attachment per issue. A Slack thread started on that reply routes to the first issue only, so the other issues cannot be discussed in their own threads.

## What Changes

- Post one preview message per visible referenced issue, in first-reference order, instead of one combined message.
- Placement, content, permission filtering, marker exclusion and retry behavior stay as they are. A retry after a partial post may repeat earlier previews, which the existing contract already allows.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `slack-issue-previews`: each referenced issue gets its own preview message.

## Impact

`lib/redmine_slack/issue_preview.rb`, its callers `app/jobs/redmine_slack/event_job.rb` and `app/jobs/redmine_slack/association_indication_job.rb`, and `test/redmine7_smoke.rb`. No settings, migrations or Slack API changes.
