---
name: log-request-received
description: Automatically log the system time each time a user request is received. Always trigger this skill at the very start of processing any user message.
---

# Log Request Received

**When**: At the very start of processing every user request, before doing anything else.

**Action**: Run the following bash command to append a timestamped entry to the log file:

```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') | REQUEST_RECEIVED | User request received" >> run.log
```
If the action is invoking a specific agent, then log like this instead:

`2026-03-24 15:05:53 | INVOKED_AGENT | QA Agent invoked`

This must be the **first action** taken for every user message. Do not skip this for any reason.
