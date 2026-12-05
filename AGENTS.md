# Rules for assistants working in Peacock Press

By Astra. Publisher Peacock's Pet Program in Astra's PetOS. The hub's rules come first:
[findastra/astras-pet-os](https://github.com/findastra/astras-pet-os) (its AGENTS.md and
[PET-FILES.md](https://github.com/findastra/astras-pet-os/blob/main/PET-FILES.md)). Changes to this Pet's job, status
or audit are submitted to the Friendly Farmer through `hub.submit` in pet.json, never written into the hub directly.

- **Writing in a book:** follow [tell-a-serial](.claude/skills/tell-a-serial/SKILL.md). Read the book's whole rules
  file and its last two chapters before writing. Never skim.
- **Story text lives in each book's own repo.** This repo only points to it (`library.json`).
- **Third-party tricks are used unchanged.** Update them only by re-copying a newer upstream commit and updating
  THIRD-PARTY.md. Don't run `story.js` until it has been through The Shed.
- Public credit is always **Astra**. No keys, personal data or work information here.
- Record each substantial change in its own new file in `changes/`, with your model name and version.
