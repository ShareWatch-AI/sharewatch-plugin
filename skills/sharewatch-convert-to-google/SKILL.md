---
name: sharewatch-convert-to-google
description: >-
  Convert an Office file or PDF into an editable Google format, after
  confirming. Use when the user wants a .docx, .xlsx, .pptx, or PDF made
  editable.
---

## Instructions

1. Identify the source: a file already shared with ShareWatch, or a file
   attached to this conversation.
2. Tell the user what will be created and ask before converting.
3. For a shared file, call `convert_to_google_format`.
4. For an attached file, call `upload_file` with conversion turned on. It
   takes files up to 20 MB.
5. Report where the new file landed. The original is left unchanged.
