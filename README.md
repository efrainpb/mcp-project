# compound-engineering-flow

Minimal Claude Code plugin POC based on an existing engineering plugin structure, but stripped down to:

- one skill: `architecture-review`
- one resource pointer: `resources/compound-engineering-plugin`

## Structure

```text
.claude-plugin/plugin.json
skills/architecture-review/SKILL.md
resources/compound-engineering-plugin/README.md
```

## Notes

- The plugin name is `compound-engineering-flow`.
- The `architecture-review` skill is adapted into a generic backend architecture review workflow.
- The resource directory is a local placeholder for `EveryInc/compound-engineering-plugin`.
