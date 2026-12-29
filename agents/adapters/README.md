# Adapters

Copy the text below into the file your tool loads from the project root: `AGENTS.md` for tools that read it, or `CLAUDE.md` for Claude Code. For other tools and local models, add it to the system instructions.

```markdown
# Agent instructions
Before any task, read and follow the operating contract at
https://github.com/rickychalz/personal-engineering-system/blob/main/agents/README.md
Domain: <name from domains.md, or "none">
If you cannot read the contract, tell the user before changing anything.
```

If the repository is private, give the agent a local clone and replace the URL with its path.
