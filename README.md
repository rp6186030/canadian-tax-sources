# canadian-tax-sources

A skill for Claude and other AI assistants that answers Canadian tax questions only from official government pages, with a link for each point.

It covers the CRA, all 10 provinces and the 3 territories.

> **Not tax advice.** This is general information. It is not affiliated with or endorsed by the Canada Revenue Agency or any government. Check the linked page before you rely on an answer.

## Why

AI assistants often answer tax questions from memory or from blogs, and tax numbers change every year. This skill makes the assistant:

- **Work out who runs the tax first.** Alberta collects its own corporate tax, Quebec runs its own income tax and QST, and BC, Saskatchewan and Manitoba run their own sales taxes.
- **Search only that government's site**, then open the page before answering.
- **Check that the rule is current.** Official pages go stale too.
- **Check every point against the page it links to**, and mark anything it cannot find as not verified.
- **Say "I couldn't find this"** instead of guessing, while still answering the parts it can support.
- **Keep client details out of searches.**

Two examples found while building it, in December 2026:

- A CRA page still listed the Class 10.1 vehicle limit as $38,000.00. Finance Canada had set it at $39,000.00 for vehicles acquired in 2026.
- BC's page on accounting services still described PST as applying from October 1, 2026. That change had been paused.

## Install

Web search must be turned on in whichever app you use. Menus were checked in December 2026 and may move.

### Chat apps

| App | How to add it |
| --- | --- |
| Claude | Plugins (or Customize > Skills) > Add, then upload [canadian-tax-sources.zip](dist/canadian-tax-sources.zip) |
| Gemini | Customize > Skills > Create > Upload, then choose [SKILL.md](skills/canadian-tax-sources/SKILL.md). Use the file, not the zip |
| ChatGPT (Business, Enterprise, Healthcare, Edu) | Skills > Add > Upload from your computer, then choose the zip |
| ChatGPT (other plans) and any other assistant | Paste the text of SKILL.md into project or custom instructions, or the start of a chat |

### Coding tools

With Node.js, the open-source [skills](https://github.com/vercel-labs/skills) installer should add it to every coding agent it finds. It collects anonymous usage data. This command has not been tested with this repo yet.

```bash
npx skills add rp6186030/canadian-tax-sources -g
```

Or clone the repo and copy the folder yourself:

```bash
git clone https://github.com/rp6186030/canadian-tax-sources.git
mkdir -p ~/.claude/skills
cp -r canadian-tax-sources/skills/canadian-tax-sources ~/.claude/skills/
```

| Tool | Folder |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |
| Antigravity | `~/.gemini/config/skills/` |

### Check that it loaded

Ask: "What is the most an employee can pay in CPP and CPP2 in 2027?" The answer should be $4,637.00, with canada.ca links.

Uploaded copies do not update themselves. Add the skill again after a new version.

## Try it

- What GST and PST do I charge on a $1,000.00 bookkeeping invoice to a Saskatchewan client?
- What is the most an employee can pay in CPP and CPP2 in 2027?
- My corporation's only office is in Calgary. Does the T2 cover its Alberta tax?

## Tests

| File | What it is |
| --- | --- |
| [tests/questions.md](tests/questions.md) | 31 questions, including stale-page traps, mixed questions, wrong-link traps, a two-message question and questions it should not answer directly |
| [tests/answers.md](tests/answers.md) | Answer key with official links and scoring |
| [tests/tester-prompt.md](tests/tester-prompt.md) | Prompts for running and marking the test with any AI |

No scores are published yet.

## Known limits

- The source restriction is an instruction to the AI, not a technical block. Check the links.
- It uses government guidance and tax treaty text, not legislation or case law. Grey areas need the statute.
- Coverage is thinner for the Atlantic provinces and the territories. Searches there often return budgets and reports instead of tax guides.
- The answer key was checked on December 22, 2026 and will go out of date.

## Changes

**December 22, 2026**, after a 52-scenario review with another AI assistant. That review was a single self-marked run on its own scenarios, not a score on the tests above.

- Answers each part of a mixed question separately
- Opens the right year's form before giving a line or box number
- Asks for the one fact that changes the result most
- Labels given, legal and calculated amounts
- Keeps outside sources away from tax conclusions, even when asked for them
- Added test questions 21 to 25

**Later the same day**, after a 69-scenario audit with another AI assistant. It marked every scenario verified, but a spot check found answers whose linked page did not state the claim.

- Added a step that checks each point in the draft against the page it links to
- Added status labels for batch answers, so a missing fact cannot be called verified
- Stopped section numbers, technical interpretations and cases being cited from memory
- Added test questions 26 to 28, and told the marker to open every link

**Later the same day**, after a 214-scenario review of the version before that audit. It was one self-marked session, and most scenarios had no answer key, so it gives no accuracy rate.

- Allowed Finance Canada's treaty pages, for treaty text only
- Added steps for finding older forms and guides
- Requires the source to match the taxpayer, tax and event, and inferences to be labelled
- Added test questions 29 to 31

## Found a mistake?

Open an issue with the question, the answer you got and the official page that shows the right one. Leave out any personal or client information.

## Licence

[MIT](LICENSE)
