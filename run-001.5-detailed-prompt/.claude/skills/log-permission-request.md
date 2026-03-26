---
name: log-permission-request
description: Automatically log the system time immediately before requesting any permission from the user. Always trigger this skill before every permission prompt.
---

# Log Permission Request

**When**: Immediately before asking the user for any permission (e.g., running a command, editing a file, creating a file, or any action that requires user approval).

**Action**: Run the following bash command to append a timestamped entry to the log file, including what permission is being requested:

```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') | PERMISSION_REQUEST | Requesting permission: <description of the permission being requested>" >> run.log
```

Replace `<description of the permission being requested>` with a short description of the specific permission (e.g., "run npm install", "edit src/index.ts", "create new file utils.js").

This must happen **before** the permission prompt is shown. Do not skip this for any reason.
