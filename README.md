# ShareWatch for Antigravity

![ShareWatch](./assets/logo.svg)

**AI access governance for Google Workspace.**
The agent reaches only the files you share. Every action logged. Nothing retained.

## Overview

ShareWatch is AI access governance for your files: it connects Antigravity to Google Docs, Sheets, and Slides through a policy-enforcing proxy built by [SynapsiumLabs](https://sharewatch.ai). One rule never changes: the agent reaches only the files you share, and is never told whether anything else exists. Enforcement lives at the infrastructure layer, below anything a prompt can talk around. Every action, and every refusal, lands in an audit log.

- **Read and search** the Docs, Sheets, Slides, PDFs, and Office files you've shared, or hand the agent a Drive link and approve access in one step.
- **Create and format** Docs with real headings, lists, and links; multi-tab Sheets; Slides presentations built from an outline.
- **Update and organize** documents, spreadsheets, slides, and folders, with per-file read-only locks, blocks, and sensitive-data filtering honored on every call.
- **Prove what happened.** Which agent, which file, what operation, when, allowed or denied and by which rule. Searchable and exportable from your dashboard. If you connect Claude or ChatGPT too, they share one log, distinguishable from each other.

## Quick start

1. Install the **ShareWatch** plugin and sign in with Google via OAuth on first use.
2. Share files from [app.sharewatch.ai](https://app.sharewatch.ai), or paste a Google Drive link in chat and the agent will hand you a grant link.
3. Ask for what you need. Everything the agent does shows up in your audit log.

## How access works

You decide what the agent can reach, and you can take it back at any time, even mid-conversation. Sharing starts file by file; wider sharing levels let you share whole folders as standing grants from your dashboard, with every access still policy-checked and logged. File content passes through and is never stored. ShareWatch has completed Google's required CASA security assessment, validated by an authorized independent lab.

## Links

- Website: https://sharewatch.ai
- Dashboard: https://app.sharewatch.ai
- MCP endpoint: `https://sharewatch.ai/mcp`
- Privacy: https://sharewatch.ai/privacy.html · Terms: https://sharewatch.ai/terms.html
