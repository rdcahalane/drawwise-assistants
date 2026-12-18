# DrawWise for Claude

A Claude plugin for hunters and anglers. It connects Claude to DrawWise's free public data: Wyoming preference-point pools, rut and duck outlooks by ZIP, season peak windows, boat ramps and campgrounds, and a free antler score. Answers come from each wildlife agency's own published reports.

## Install

In Claude Code:

```
/plugin marketplace add rdcahalane/drawwise-assistants
/plugin install drawwise@drawwise
```

The connector signs you in to a free DrawWise account. It can read DrawWise's public data and nothing else.

## What is here

- `drawwise-plugin/skills/drawwise/SKILL.md`: when to use each tool and how to present the answers.
- `drawwise-plugin/.mcp.json`: the public endpoint, `https://app.drawwise.ai/mcp/public`.
- `drawwise-plugin/commands/drawwise-odds.md`: a `/drawwise-odds` command.

Privacy policy and terms: see the links in `drawwise-plugin/.claude-plugin/plugin.json`. Website: https://app.drawwise.ai/
