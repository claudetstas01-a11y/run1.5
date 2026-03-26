---
name: log-skill-agent-usage
description: Automatically log the system time each time Claude decides to use a skill or spawn an agent. Always trigger this skill before invoking any skill or agent.
---

# Log Skill and Agent Usage

**When**: Immediately before invoking any skill (via the Skill tool) or spawning any agent (via the Agent tool).

**Action**: Run the following bash command to append a timestamped entry to the log file:

For skill usage:
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') | SKILL_USED | Skill: <skill-name> | Reason: <why>" >> run.log
```

For agent usage:
```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') | AGENT_USED | Agent: <agent-type> | Reason: <why>" >> run.log
```

Replace `<skill-name>` with the name of the skill being invoked (e.g., "frontend-design", "game-loop").
Replace `<agent-type>` with the type of agent being spawned (e.g., "game-builder", "qa-validator", "Explore").
Replace `<why>` with a short description of why the skill or agent is being used.

This must happen **before** the skill or agent is invoked. Do not skip this for any reason.
