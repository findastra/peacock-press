# Peacock Press

*By Astra.*

Publisher Peacock's Pet Program in [Astra's PetOS](https://github.com/findastra/astras-pet-os) (Pet Program #88).
Peacock Press is the home for every book and story Astra writes: novels, bedtime serials and whatever comes next.

## What it does

- **Keeps the library.** [`library.json`](library.json) lists every book, where its text lives, which rules file an
  agent must read before writing in it, and how far it has got. The story text stays in each book's own repo.
- **Carries the writing tricks.** Open a Claude Code session here and it loads:
  - Astra's own trick, [`tell-a-serial`](.claude/skills/tell-a-serial/SKILL.md): read the whole rulebook first, check
    every new detail against it, read each part aloud in full, then push it or change it.
  - 24 tricks from Story Skills and 6 from Author Toolkit (continuity, series bibles, voice, structure, line editing
    and more). Where they come from: [THIRD-PARTY.md](THIRD-PARTY.md).

## The method

[METHOD.md](METHOD.md) explains the Read-Aloud Method: how Astra writes serials with an AI, why it works, and how
anyone can copy this repo and do the same. A rules-file template for a new book is in [`templates/`](templates/).

## The library today

| Book | Where it lives | Rules an agent reads first |
| --- | --- | --- |
| Wren and Halyard | [findastra/wren-and-halyard](https://github.com/findastra/wren-and-halyard) (private) and its Claude Doc | `WRITING-GUIDE.md` |
| Iris, the Origin Story | [findastra/iris-the-origin-story](https://github.com/findastra/iris-the-origin-story) | `canon/rules.md`, `canon/characters.md` |

## How to run it

Open Claude Code (or Codex) in this folder and ask to continue a story. The agent reads `library.json`, opens that
book's repo and follows `tell-a-serial`. To add a book, add it to `library.json`.

## Limits

- No Pet Program page yet: the framework page, tool boxes, System Map node and art are not built.
- No tools yet (code that runs with no AI). A continuity checker is the first one planned.
- The third-party tricks were scanned but not read line by line, and Story Skills' bundled CLI (`story.js`) has not
  been reviewed or run. See [THIRD-PARTY.md](THIRD-PARTY.md).
- Publisher Peacock is not on the farm yet: Astra moves him in from the hub's candidates.
