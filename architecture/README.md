Observability architecture files

Files created:
- observability-architecture.mmd — Mermaid source diagram
- observability-architecture.md — Markdown with embedded Mermaid block

Render instructions

- Using VS Code: open `observability-architecture.md` and use a Mermaid preview extension (e.g., "Markdown Preview Enhanced" or "Mermaid Preview").

- Using the Mermaid CLI (no install required via npx):

```bash
npx -y @mermaid-js/mermaid-cli -i architecture/observability-architecture.mmd -o architecture/observability-architecture.png
```

- If you have `mmdc` installed globally:

```bash
mmdc -i architecture/observability-architecture.mmd -o architecture/observability-architecture.png
```

Notes
- Edit the .mmd source to tweak layout, labels, or colors. The `.md` includes the same diagram for quick preview inside editors that render Mermaid blocks.
