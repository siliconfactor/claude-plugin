# silicon-factor-tools

Claude Code plugin marketplace by Silicon Factor.

## Install

```
/plugin marketplace add <owner>/claude-plugin
/plugin install anti-hallucination@silicon-factor-tools
/plugin install pico2w@silicon-factor-tools
```

For local testing, add the folder instead: `/plugin marketplace add F:/path/to/claude-plugin`.

## Plugins

| Plugin | Contents |
|---|---|
| `anti-hallucination` | Skill `anti-hallucination` + command `/hallucination-check`. Third-party, MIT © Ryan Wilson, from [Telos-evals/anti-hallucination](https://github.com/Telos-evals/anti-hallucination). |
| `pico2w` | Skill `pico2w`: Raspberry Pi Pico 2 W with MicroPython and Thonny. |

## Layout

```
.claude-plugin/marketplace.json
plugins/<name>/.claude-plugin/plugin.json
plugins/<name>/skills/<skill>/SKILL.md
plugins/<name>/commands/*.md
```
