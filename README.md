# daki-claude-plugins

Personal Claude Code plugins.

## Install (any machine, one-time)

```
/plugin marketplace add https://github.com/kizunadaki-ux/daki-claude-plugins
/plugin install spec-first@kizunadaki-ux-daki-claude-plugins
```

## Plugins

### spec-first

Enforces spec-first development: read spec → plan → approve → implement.

Activates automatically when you describe a feature to build. Produces a
detailed plan (files, line numbers, data flow, test scenarios) and waits
for your "go" before touching any files.
