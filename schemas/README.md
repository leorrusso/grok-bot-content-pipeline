# Schemas

- [content-package.schema.json](content-package.schema.json): the package every stage reads and writes. Validate with any JSON Schema 2020-12 validator (YAML packages can be converted to JSON first).
- Status vocabulary and the allowed transitions are in [../docs/architecture.md](../docs/architecture.md).

## Stage ownership

| Section | Written by | Read by |
| --- | --- | --- |
| `research` | Researcher | Strategist, Copywriter |
| `strategy` | Strategist | everyone downstream |
| `copy` | Copywriter | Designer, Video editor, Reviewer, Publisher |
| `design` | Designer | Video editor, Reviewer |
| `video` | Video editor | Reviewer |
| `review` | Reviewer | Strategist, Coordinator |
| `approval` | Coordinator (quoting the owner) | Publisher |
| `publish` | Publisher | Coordinator |

## Rules

- A stage only edits its own section. To change another stage's section, send it back to that stage with an issue.
- `copy.screens[].text` is the single source of truth for on-image text; the designer copies it word for word.
- `approval.package_version` must equal `version` at publish time; any edit after approval invalidates it.
