## MODIFIED Requirements

### Requirement: Reply once in the source conversation
An eligible new message with visible issue references SHALL produce one preview reply per referenced issue, each issue once and in first-reference order, excluding issue IDs named by `#N+=` markers. A thread reply MUST receive the previews in the same thread; a top-level message MUST receive them at the conversation's top level. Change and deletion events MUST NOT produce previews.

#### Scenario: Top-level and threaded references
- **WHEN** an eligible top-level message references visible issues
- **THEN** a separate preview for each issue is posted at the top level of the same conversation, so a thread can be started on each one
- **AND** for an eligible thread reply the previews instead use that reply's parent thread

#### Scenario: Explicit import marker and other references
- **WHEN** text includes `#123+=`, another occurrence of `#123`, and a reference to another visible issue
- **THEN** the marker's issue is excluded from the previews and the other issue is previewed normally

#### Scenario: Retried event
- **WHEN** Slack repeats a new-message callback or a preview attempt is retried after an uncertain or partial post
- **THEN** repeated previews are allowed without adding preview deduplication storage
