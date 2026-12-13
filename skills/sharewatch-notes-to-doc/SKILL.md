---
name: sharewatch-notes-to-doc
description: >-
  Turn notes into a formatted Google Doc with headings, lists, and links. Use
  when the user wants conversation content saved as a proper document.
---

## Instructions

1. Take the user's notes, or the part of the conversation they point to.
2. Call `create_document` with the content.
3. Call `format_document` on the new document so headings, lists and links
   become real formatting. Always do this step after creating.
4. Give the user the link and offer a revision pass.
