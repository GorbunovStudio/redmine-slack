# Proposal

## Why

Comment notifications send the whole note as message text. Slack splits text over about 4,000 characters into several messages and never collapses it, so long comments flood the channel. In the last 12 months 311 of 7,913 public comments (3.9%) were over 4,000 characters.

## What Changes

- The comment notification keeps the issue link, automatic mentions and "X commented:" in the message text and moves the note into a message attachment, which Slack collapses behind "Show more".
- Slack stops showing attachment text after about 8,100 characters without marking the cut. Notes over 7,500 characters are therefore cut between paragraphs, an open code fence is closed, and a "Full comment in Redmine →" link to the journal follows.
- The upload API cannot carry attachments, so comments with images post the comment message first and share the images as a reply in its thread (operator decision). The images are uploaded before the message is posted; a failure while sharing them retries the whole delivery and can duplicate the message.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `slack-workflow-notifications`: comment message layout and the length bound of its body.
- `slack-app-delivery`: comment images move from the upload's `initial_comment` to a thread reply, and upload retry semantics follow.

## Impact

`lib/slack_listener.rb` (comment composition), `app/jobs/redmine_slack/delivery_job.rb` (body attachment), `test/redmine7_smoke.rb`. Envelopes queued before deployment have no body and keep the old layout. No settings, scopes, migrations or new Slack methods.

## Evidence

Posted to the Redmine (TEST) app on 2026-12-01: three section blocks of 2,086 characters stayed one message but never collapsed; single sections of 2,950 characters or 40 lines did not collapse; attachment text collapsed, rendered bold, italic, code, links, mentions, code blocks and quotes, and was cut silently after about 8,100 of 9,869 characters; three attachments of 6,657 characters each showed in full, each with its own "Show more".
