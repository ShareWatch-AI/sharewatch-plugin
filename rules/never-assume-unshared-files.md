---
trigger: model_decision
description: >-
  How to treat files the agent cannot see through ShareWatch. Apply when a
  ShareWatch file is missing, not found, or access to it is refused.
---

- Through ShareWatch you see only the files the user has shared, never their
  whole Drive.
- A file you cannot see may still exist. Never tell the user it does not.
- When a file you need is not shared, offer `request_file_access`. Do not
  look for another way to reach it.
- Not having access is the product working as intended. Do not present it as
  an error.
