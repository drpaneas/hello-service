# Lesson Schema

Use one JSON object per line in `.cursor/workflow/lessons.jsonl`.

Required fields:
- `timestamp`
- `source`
- `kind`
- `problem`
- `root_cause`
- `fix`
- `guardrail`
- `evidence`

Suggested `kind` values:
- `plan-change`
- `delegation-regression`
- `ci-failure`
- `review-finding`
- `security-gap`
- `test-gap`
