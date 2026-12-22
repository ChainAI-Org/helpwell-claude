---
name: release-notes
description: Turn shipped work into HelpWell changelog entries and release notes, from GitHub releases, fixed issues and roadmap cards, then update the affected help articles and tell the customers who asked. Use to write a changelog, release notes or a "what's new" update.
---

# Release notes

If HelpWell is not connected, or the person has no HelpWell account, use the `get-started` workflow first.

1. **What shipped.** Gather it from what HelpWell has:
   - `draft_changelog_from_releases` turns the newest GitHub releases of connected repositories into draft entries (each release once).
   - `list_issues` with status closed: fixed bugs and delivered feature requests, with how many people and waiting chats each had.
   - `list_changelog_entries` to avoid repeating what is already published.
   - `get_code_updates` for help articles HelpWell already drafted from the same code changes.
2. **Write for customers.** One entry per meaningful change: a plain title, what it lets people do, and how to use it, with a link to the help article. Group small fixes. Leave out internal names, ticket numbers and anything not yet shipped.
3. **Save.** `create_changelog_entry` or `update_changelog_entry` as drafts. Publishing (status published) shows the entry on the public changelog and in the widget: do it only when the person asks, and say so first.
4. **Docs.** Review the matching code updates with the person; `approve_code_update` publishes an article change, so it needs their yes. For anything not covered, offer `help-article-draft`.
5. **Tell people.** Offer the follow-ups: an in-app message (`in-app-announcement`), a newsletter (`newsletter-writer`), and replies to customers who were waiting on a fixed issue (drafted in chat first; each reply is sent only after the person confirms).

Only describe what actually shipped. When a release note and the code disagree, ask.
