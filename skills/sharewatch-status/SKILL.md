---
name: sharewatch-status
description: >-
  Report the ShareWatch connection: account, health, and what agents can
  reach. Use when sharing seems broken, files seem missing, or the user asks
  what's connected.
---

## Instructions

1. Call `get_status`.
2. Report which account or accounts are connected, whether each connection
   is healthy, and how many files are shared.
3. Repeat each connection's description of its reach exactly as the tool
   returned it.
4. If something needs setting up, say exactly what and point the user to
   https://app.sharewatch.ai.

Do not list file names unless the user asks. Offer `list_files` as the next
step.
