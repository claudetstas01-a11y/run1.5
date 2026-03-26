---
name: log-iteration-complete
description: Automatically log the system time each time Claude has finished iterating on a user request. Always trigger this skill when you have completed all work for a user message.
---

# Log Iteration Complete

**When**: Immediately after finishing all work for a user request, right before sending the final response.

**Action**: Run the following bash command to append a timestamped entry to the log file:

```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') | ITERATION_COMPLETE | Finished iterating on user request" >> run.log
```

This must be the **last action** taken for every user message. Do not skip this for any reason.
