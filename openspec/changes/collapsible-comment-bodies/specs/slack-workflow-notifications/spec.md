## ADDED Requirements

### Requirement: Comment bodies are collapsible and bounded
A comment notification SHALL carry the issue link, automatic mentions and the "commented:" header as message text, and the Slack copy of the note as one message attachment formatted with mrkdwn. A note longer than 7,500 characters SHALL be cut at the last paragraph, line or word boundary in its second half, close an open code fence, and end with a link to the journal in Redmine.

#### Scenario: Ordinary comment
- **WHEN** an eligible comment of at most 7,500 characters is delivered
- **THEN** the message text holds the issue link, automatic mentions and "commented:", without the note
- **AND** a single attachment holds the whole note with its rendered mentions and escaped literal controls

#### Scenario: Long comment
- **WHEN** an eligible note is longer than 7,500 characters
- **THEN** the attachment holds a prefix of the note ending at a boundary, followed by a "Full comment in Redmine →" link to `/issues/<id>#change-<journal id>`
- **AND** a code fence left open by the cut is closed before the link

#### Scenario: Note empty after image markup removal
- **WHEN** an image-only note leaves no text for Slack
- **THEN** the notification has no body attachment

#### Scenario: Envelope queued before this change
- **WHEN** a queued comment envelope has no separate body
- **THEN** it is delivered with its original text unchanged
