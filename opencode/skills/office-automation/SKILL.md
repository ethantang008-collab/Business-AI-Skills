---
name: office-automation
description: Design safe office automation requirements before writing or running scripts, integrations or workflows.
license: MIT
compatibility: opencode
---

# Office automation

1. Identify trigger, input source, destination, data classification, expected output, owner and rollback method.
2. Default to read-only preview mode. Present proposed changes before any bulk write, send, upload or deletion.
3. Never request, store or print passwords, API keys, browser cookies or access tokens in prompts, logs or repositories.
4. For email, CRM, cloud storage, finance and HR systems, require explicit confirmation immediately before an external write.
5. Add test data, error handling, audit records and an easy stop condition before production use.

