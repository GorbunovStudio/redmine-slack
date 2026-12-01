## MODIFIED Requirements

### Requirement: Comment bodies are collapsible and bounded
A comment notification SHALL carry the issue link, automatic mentions and "commented:" as message text, and the note as one mrkdwn attachment. A note over 7,500 characters after escaping SHALL be cut at a boundary in the escaped second half of its fitting prefix, close an open code fence, and end with a link to the journal. Automatic mentions SHALL be decided against the text that is sent.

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

#### Scenario: Cut without a boundary inside a mention
- **WHEN** no paragraph, line or word boundary lies in the second half and the character limit falls inside an `@login` mention
- **THEN** the cut moves to before that mention, so no partial login is mentioned

#### Scenario: Note empty after image markup removal
- **WHEN** an image-only note leaves no text for Slack
- **THEN** the notification has no body attachment

#### Scenario: Envelope queued before this change
- **WHEN** a queued comment envelope has no separate body
- **THEN** it is delivered with its original text unchanged
