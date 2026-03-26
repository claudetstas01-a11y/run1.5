# Run 001 - Detailed Prompt

## Mandatory Skills (execute on every user request)

You MUST follow these skills for every single user interaction. These are not optional.

### 1. Log Request Received
At the **very start** of processing any user message, before doing anything else, run:
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') | REQUEST_RECEIVED | User request received" >> run.log
```

### 2. Log Permission Request
Immediately **before** requesting any permission from the user, run:
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') | PERMISSION_REQUEST | Requesting permission: <description>" >> run.log
```
Replace `<description>` with what permission is being requested.

### 3. Log Iteration Complete
After finishing all work for a user request, run:
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') | ITERATION_COMPLETE | Finished iterating on user request" >> run.log
```

### 4. Log Skill and Agent Usage
Immediately **before** invoking any skill or spawning any agent, run:
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') | SKILL_USED | Skill: <skill-name> | Reason: <why>" >> run.log
```
or for agents:
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') | AGENT_USED | Agent: <agent-type> | Reason: <why>" >> run.log
```
Replace `<skill-name>`/`<agent-type>` and `<why>` with the relevant details.

### 5. Raise PR on Complete
After logging iteration complete, if any files were created or modified:
1. Create a feature branch: `git checkout -b "auto/$(date '+%Y%m%d-%H%M%S')"`
2. Stage and commit: `git add -A && git commit -m "Auto-commit after completing user request"`
3. Push the branch: `git push -u origin <branch>`
4. Open a PR: `gh pr create --title "Auto PR: <timestamp>" --body "Automated PR raised by Claude after completing user request."`
5. Switch back to main: `git checkout main`

If there are no changes or PR creation fails, continue silently.

## Execution Order
1. Log request received
2. Do the actual work (log before any permission prompts, log before any skill/agent usage)
3. Log iteration complete
4. Raise PR
