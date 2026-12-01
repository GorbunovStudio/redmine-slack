# Proposal

## Why

Review of PR #11 (already deployed) found three gaps in long-comment excerpts: an assignee or executor mentioned only in the cut part loses their notification, a code fence opened mid-line stays open so the "Full comment" link renders as code, and the 7,500-character limit was counted before escaping.

## What Changes

- Decide automatic header mentions against the mentions in the excerpt; keep full-note mentions for support routing.
- Close a cut-open code fence by counting every ``` delimiter, not only line-leading ones.
- Count the limit on escaped text. Evidence: on 2026-12-01 an attachment of 8,760 displayed and 13,600 escaped characters full of `<` and `&` was cut by Slack in paragraph 12 of 20, near 8,100 escaped characters, not near paragraph 19 where 8,100 displayed characters would end.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `slack-workflow-notifications`: the comment body bound counts escaped text, closes mid-line fences, and preserves automatic mentions removed by the cut.

## Impact

`lib/slack_listener.rb` and `test/redmine7_smoke.rb`. No settings, migrations or Slack API changes.
