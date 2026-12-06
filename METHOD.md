# The Read-Aloud Method

*By Astra.*

How Astra writes long serial fiction with an AI, and how you can do the same. This is the method behind
*Wren and Halyard* and *Iris, the Origin Story*. Peacock Press is the working kit for it: copy this repo and you have
everything below.

## The idea in one line

The AI drafts. You listen, catch, decide and keep the rules. Every correction becomes a written rule, so the next
session can't make the same mistake.

## Why it works

Most people who write with AI generate whole chapters and find the problems later, after they've piled up across a
book. This method catches them in the part where they happen:

- **You hear every word.** Each chapter comes in two or three parts of about 1,000 words, read aloud in full. Listening
  catches what skimming misses: a character who suddenly knows too much, a detail that contradicts the plan, a line that
  sounds like no human would say it.
- **Nothing is saved until you say so.** After each part you either say "push it" (save it) or name the change.
- **The rules live in a file, not in the chat.** One rules file per book holds the plan, the characters, the story so
  far and every rule you've ever had to say out loud. Every session reads the whole thing before writing a word. A
  chat forgets; the file doesn't.
- **Every correction becomes a rule.** When you catch a mistake, the fix goes into the rules file in the same save,
  so it's fixed for every future session, not just this one.
- **The story can do two jobs.** *Wren and Halyard* teaches real cybersecurity inside a thriller, one concept per
  chapter, in plain words. Pick something you want to learn and make it part of the story's contract.

## The loop

1. **Start a session** in your book's repo (or in Peacock Press). The agent loads `tell-a-serial`, reads the whole
   rules file and the last two chapters.
2. **It tells the next part**, numbered (37.1, 37.2, ...), in full.
3. **You answer:** "push it", or the change you want.
4. **On "push it"** it saves that part to your repo (and anywhere else you keep the book) and moves on.
5. **On a change** it rewrites only that passage, reads it back, and saves once you're happy. If the mistake could
   happen again, it adds a rule.
6. **At the end of a chapter** it updates the chapter list and the "story so far".

## The mistakes this catches (real ones, from one evening)

| What went wrong | The rule that fixed it |
| --- | --- |
| Two puppies were written as littermates, but the plan has them parenting a puppy later | Check every new detail (family ties, ages, future plot) against the whole rules file |
| A character noticed a villain's habit that the plan saves for the last book | Characters only know what they've lived |
| A character referred to "chapter twenty-nine" | Never break the fourth wall |
| A wedding photographer suddenly talked like a security engineer | Side characters have their own skills |
| The agent summarised a part on a voice call instead of reading it | Always read the whole part |

## Set it up yourself

1. Copy this repo (or start from it as a template).
2. Make a repo for your book with a `chapters/` folder and a rules file. Start from
   [`templates/WRITING-GUIDE-TEMPLATE.md`](templates/WRITING-GUIDE-TEMPLATE.md).
3. Add your book to [`library.json`](library.json).
4. Open Claude Code in either repo and say "continue the story". Or, in the Claude apps, add `tell-a-serial` and the
   writing skills to your account.
5. Talk to it. Correct it. Let the rules file grow.

## Being honest about the AI

- **In the book:** a short author's note at the back. Say plainly that you wrote it with an AI, what you did (the
  story, the plan, the rules, every edit, every decision) and what the AI did (the drafting). Readers appreciate it.
- **Selling on Amazon:** Kindle Direct Publishing asks you to say whether a book contains AI-generated content when you
  publish. It counts text created by an AI tool as AI-generated even if you edited it heavily afterwards; text you
  wrote yourself and only polished or brainstormed with AI is "AI-assisted" and needn't be disclosed
  ([KDP content guidelines](https://kdp.amazon.com/help/topic/G200672390), checked 2026-12-05). With this method the
  AI drafts the prose, so tick the box.
- **Online:** this guide is the long version. Link it from the book's page and your website.
- **Naming the tools** is your choice. Saying which AI you used is how other writers find the method.

## What's in the kit

- `library.json`: your books, where each lives, which rules file to read.
- `.claude/skills/tell-a-serial/`: the loop and the checks above, as a skill.
- Story Skills and Author Toolkit (MIT, third-party): continuity, series bibles, voice, structure, line editing.
  Credits in [THIRD-PARTY.md](THIRD-PARTY.md).
- `templates/`: a rules-file template to start a new book.
