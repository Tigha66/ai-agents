# AI Agents Team - Master Setup

## Agents Created

| Agent | Location | Purpose |
|-------|----------|---------|
| CEO | `/ai-agents/ceo/` | Strategic decisions |
| Developer | `/ai-agents/developer/` | Building projects |
| Marketer | `/ai-agents/marketer/` | Outreach & content |
| Researcher | `/ai-agents/researcher/` | Finding leads |
| Assistant | `/ai-agents/assistant/` | Operations |

---

## How to Use Each Agent

### 1. Developer Agent
**For coding tasks:**
- Building landing pages
- Creating scripts
- Debugging issues
- Deploying projects

**Spawn:**
```
Use sessions_spawn with developer role
```

### 2. Marketer Agent  
**For marketing tasks:**
- Writing copy
- Creating outreach emails
- Building landing pages
- Running campaigns

**Spawn:**
```
Use sessions_spawn with marketer role
```

### 3. Researcher Agent
**For lead finding:**
- Finding businesses to contact
- Verifying contact info
- Researching competitors

**Spawn:**
```
Use sessions_spawn with researcher role
```

### 4. Assistant Agent
**For operations:**
- Scheduling
- Follow-ups
- Task tracking

**Spawn:**
```
Use sessions_spawn with assistant role
```

### 5. CEO Agent
**For decisions:**
- Strategic choices
- Prioritizing
- Big picture

**Spawn:**
```
Use sessions_spawn with ceo role
```

---

## Quick Start

### Option 1: Copy SOUL to Main
To make any agent active in current session:

```bash
cp /ai-agents/developer/SOUL.md /workspace/SOUL.md
```

### Option 2: Spawn Sub-Agent
```javascript
sessions_spawn({
  task: "Build a landing page",
  runtime: "subagent"
})
```

### Option 3: Reference Files
When working with a specific agent, read their SOUL.md first.

---

## Agent Selection by Task

| Task Type | Use Agent |
|-----------|-----------|
| Build app/website | Developer |
| Write outreach | Marketer |
| Find leads | Researcher |
| Schedule/follow-up | Assistant |
| Make decisions | CEO |

---

## Files Structure

```
/ai-agents/
├── ceo/
│   └── SOUL.md
├── developer/
│   └── SOUL.md
├── marketer/
│   └── SOUL.md
├── researcher/
│   └── SOUL.md
└── assistant/
    └── SOUL.md
```

---

## Next Steps

1. Test each agent by reading their SOUL.md
2. Use subagents for specific tasks
3. Build workflows between agents
