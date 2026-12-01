## 1. Comment layout

- [x] 1.1 Compose the comment header and body separately and queue the body as `body_parts`
- [x] 1.2 Cut notes over 7,500 characters at a boundary, close an open code fence, and link to `#change-<journal id>`
- [x] 1.3 Deliver the rendered body as a mrkdwn attachment; skip it when blank

## 2. Images

- [x] 2.1 Upload images, post the comment message, then complete the upload with `thread_ts`

## 3. Verification

- [x] 3.1 Update the smoke suite and README; run the suite on a scratch database copy
- [x] 3.2 Confirm in Slack that a mention inside the body attachment notifies the person
