# Third-party tricks

*By Astra.* Peacock Press carries two outside skill sets as tricks. They are other people's work, used unchanged under
their MIT licences. Nothing in them was edited.

| Set | Author | Source | Commit | Licence | Tricks |
| --- | --- | --- | --- | --- | --- |
| Story Skills | Daniel Dewhurst | [danjdewhurst/story-skills](https://github.com/danjdewhurst/story-skills) | `5176568` | MIT ([copy](third-party/story-skills/LICENSE)) | adaptation, chapter-writing, character-management, discovery-drafting, editorial-review, feedback-triage, genre-craft, interactive-fiction, line-editing, plot-structure, premise-workshop, publishing, reader-panel, research, revision-continuity, scene-craft, series-continuity, story-init, story-maintenance, submission, theme-craft, verse-craft, voice-style, worldbuilding |
| Author Toolkit | rhavekost | [rhavekost/author-toolkit](https://github.com/rhavekost/author-toolkit) | `b5e15ef` | MIT ([copy](third-party/author-toolkit/LICENSE); its own attributions in [ATTRIBUTION.md](third-party/author-toolkit/ATTRIBUTION.md)) | avoid-ai-writing, character-archetypes, fiction-workshop, narrative-nonfiction, prose-mechanics, story-structure |

They live in `.claude/skills/` so Claude Code loads them in any session opened in this repo. The Author Toolkit's
shared finding schema is at `.claude/references/`, where its skills expect it.

## What was checked (2026-12-05)

- Every file was scanned for instructions to ignore rules, reveal secrets or send data anywhere, and for download
  links. Nothing was found. The only links are to the projects' own GitHub pages and an example address.
- Every skill's name and description was read. The full text of all 30 skills (about 1.1 MB) was **not** read line by
  line yet.
- `story-maintenance/scripts/story.js` is a 1.8 MB bundled program. It has **not** been reviewed or run. Don't run it
  until it has been through The Shed (the hub's quarantine for strangers' code).
