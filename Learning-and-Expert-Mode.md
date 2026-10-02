# Learning and Expert mode

DrupalClaw has two interaction modes. Switch between them in the top bar.

| Mode | What the agent does |
|---|---|
| **Learning** | After every non-trivial operation it adds a `💡 How to replicate manually:` block with the real shell commands it ran, and offers a step-by-step explanation if you want to go deeper |
| **Expert** | Concise answers: no didactic blocks and no explanations unless you ask |

## When to use each

- **Learning** is meant for people new to Drupal, Composer, Drush or Docker: you watch a working site come together and learn the commands in context
- **Expert** is for when you already know the commands and want the result with less noise

## Details

- The mode is stored in `/workspace/.piclaw/user-prefs.json`, so it survives restarts
- All Drupal skills respect the mode. The didactic block is generated separately from the raw command output, so it is not affected by skills that trim verbose output

## Related

- [Skill Conventions](Skill-Conventions) — how skills write their output
