## MODIFIED Requirements

### Requirement: Comment bodies are collapsible and bounded
A comment notification SHALL carry the issue link, automatic mentions and the "commented:" header as message text, and the Slack copy of the note as one message attachment formatted with mrkdwn. A note longer than 7,500 characters after Slack escaping SHALL be cut at the last paragraph, line or word boundary in the second half of its fitting prefix, both measured after escaping, close an open code fence, and end with a link to the journal in Redmine. Automatic header mentions SHALL be decided against the text that is sent.

#### Scenario: Ordinary comment
- **WHEN** an eligible comment of at most 7,500 escaped characters is delivered
- **THEN** the message text holds the issue link, automatic mentions and "commented:", without the note
- **AND** a single attachment holds the whole note with its rendered mentions and escaped literal controls

#### Scenario: Long comment
- **WHEN** an eligible note is longer than 7,500 characters after escaping `&`, `<` and `>`
- **THEN** the attachment holds a prefix of the note of at most 7,500 escaped characters ending at a boundary, followed by a "Full comment in Redmine →" link to `/issues/<id>#change-<journal id>`
- **AND** a code fence left open by the cut, including one opened mid-line, is closed before the link

#### Scenario: Mention removed by the cut
- **WHEN** the assignee or executor is mentioned only in the part of a long note that was cut
- **THEN** the header mentions them as it does for a comment that does not mention them
- **AND** support-channel routing still considers every mention in the full note

#### Scenario: Note empty after image markup removal
- **WHEN** an image-only note leaves no text for Slack
- **THEN** the notification has no body attachment

#### Scenario: Envelope queued before this change
- **WHEN** a queued comment envelope has no separate body
- **THEN** it is delivered with its original text unchanged
