---
name: sharewatch-protect-a-file
description: >-
  Make a shared file read-only for agents, or block agent access. Use when the
  user wants to protect, lock, or cut off a file.
---

## Instructions

1. Identify the file. If the user is unsure of its name, offer `search_files`
   or `list_files`.
2. Ask which they want: agents may read it but never change it (read-only),
   or agents may no longer open it at all (block).
3. Before acting, tell the user this is one-way for agents. Only they can
   undo it, from ShareWatch at https://app.sharewatch.ai. Wait for their yes.
4. Call `set_file_read_only` for read-only, or `block_file` for a block.
5. Confirm what changed in one sentence. For a block, say that agents can no
   longer open the file; its name may still appear in listings.
