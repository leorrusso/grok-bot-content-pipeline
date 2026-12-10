# Example: a personal MCP server for a specialist

## Mission

Shows the shape of a small, own-built MCP server that gives one specialist bot structured access to one service, instead of free-form scraping.

## Inputs

- A service with a database or API you control

## Outputs

- A handful of narrowly scoped tools, for example: `list_routines`, `get_routine`, `update_routine`, `log_session`, `get_progress`

## Handoff format

Register the server as a connector in Grok Bot, then give the connector to the specialist only.

## Quality checklist

- [ ] Each tool does one thing and validates its input
- [ ] Read tools are separate from write tools
- [ ] The server authenticates the caller; credentials come from the environment
- [ ] Responses are compact (IDs and summaries), not whole tables
- [ ] No destructive tool (delete) without a confirmation parameter
- [ ] Logs never contain secrets

> Replace placeholders such as `<<BRAND_NAME>>`, `<<HANDLE>>`, `<<LANGUAGE>>` and `<<WORKSPACE_DIR>>` before using this profile.
