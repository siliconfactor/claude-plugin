# silicon-factor-tools

Claude Code plugin marketplace by Silicon Factor.

## Install

```
/plugin marketplace add <owner>/claude-plugin
/plugin install anti-hallucination@silicon-factor-tools
/plugin install raspberry-pi-pico@silicon-factor-tools
```

For local testing, add the folder instead: `/plugin marketplace add F:/path/to/claude-plugin`.

## Plugins

| Plugin | Contents |
|---|---|
| `anti-hallucination` | Skill `anti-hallucination` + command `/hallucination-check`. Third-party, MIT © Ryan Wilson, from [Telos-evals/anti-hallucination](https://github.com/Telos-evals/anti-hallucination). |
| `raspberry-pi-pico` | Skills `raspberry-pico-2-w` (Raspberry Pi Pico 2 W) and `pimoroni-pico-plus-2` (Pimoroni Pico Plus 2), both MicroPython + Thonny. |

## Layout

```
.claude-plugin/marketplace.json
plugins/<name>/.claude-plugin/plugin.json
plugins/<name>/skills/<skill>/SKILL.md
plugins/<name>/commands/*.md
```
