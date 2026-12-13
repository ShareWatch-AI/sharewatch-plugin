---
name: sharewatch-share-a-file
description: >-
  Request access to a Google Drive file the agent can't see yet. Use when the
  user names or links a Drive file that isn't in the shared list.
---

## Instructions

1. Find out which file the user means. If they have not said, ask for its
   name or its Drive link. Handle one file at a time.
2. If they gave a Drive link, call `access_file_by_url` with it. When the file
   is already shared the tool returns its content, so carry on with the task.
   Otherwise it returns a grant link.
3. If they gave a name, call `request_file_access` with the name in their own
   words and a one-line reason.
4. Show the user the link. Tell them that opening it grants nothing by
   itself: they pick the file and approve it there, signed in as themselves.
5. When they say they have approved it, find the file with `search_files` by
   name and continue with what they asked for.

Never say whether a file that is not shared exists. A shared folder does not
share the files inside it, so ask for the file itself.
