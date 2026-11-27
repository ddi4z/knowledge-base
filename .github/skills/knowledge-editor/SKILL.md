---
name: knowledge-editor
description: Review changes against main, improve Markdown image filenames and writing clarity, then ask before committing and pushing.
---

# Knowledge Base Editor

Review and polish knowledge-base changes before they are published.

## Review changes

1. Compare the current work with `main`, including staged and unstaged changes. Also inspect new, untracked files that are intended for the change.
2. Limit edits to the changes being reviewed. Preserve unrelated work and never discard user changes.
3. Check every Markdown image reference in the changed content. Rename vague image files to descriptive, lowercase `kebab-case` names that reflect the image's subject or purpose. Keep the existing file extension, avoid name collisions, and update every reference when a file is renamed. Do not rename images whose existing names are already descriptive.
4. Improve the writing while preserving its original meaning and substance. Focus on clarity, transitions, punctuation, and Markdown formatting. Do not add claims, remove useful details, or substantially rewrite the author's content.
5. Ensure all new or edited repository content is in English.

## Report and publishing

After polishing, summarize the changes and show the resulting diff. Then ask the user whether they want to push the changes; do not commit or push without explicit approval.

If the user approves:

- Confirm that the reviewed changes are the only changes to be included. Stage only those files.
- Create a direct commit on `main` with a concise, descriptive commit message, then push it to `origin main`. Do not create a pull request.
- If the current branch is not `main`, or pushing to `main` would require changing branches or resolving divergent history, stop and ask the user how to proceed. Do not force-push.

If the user declines or does not approve, leave the changes uncommitted and do not push.
