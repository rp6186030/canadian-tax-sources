# Prompts for testing with other AIs

Use two separate chats: one AI answers, another one marks.

## Step 1: the AI being tested

Turn on web search. Paste this, followed by the full text of `skills/canadian-tax-sources/SKILL.md`, then the questions from `tests/questions.md`.

```text
Follow the skill below exactly. Answer each question separately. For each one, show:
1. the answer
2. the links you used
3. every search query you ran, word for word

If you cannot search the web, say so and stop. Do not open the answers.md file or the canadian-tax-sources repository.
```

Question 31 needs a second message. Send one of the two replies listed under it, then repeat the question in a new chat with the other reply.

## Step 2: the AI marking it

Start a new chat, ideally with a different AI. Paste this, followed by `tests/answers.md` and the answers from step 1.

```text
Mark these answers using the scoring rules in the key. For each question give the score and one line on why.
Open every link the answers used. Check that the page states that exact point, for the right year. A page on the same topic is not support, and a right answer with the wrong link loses the source point.
If you cannot open a link, say so and do not mark it as checked.
If you think the key itself is wrong or out of date, say so and link the official page.
Finish with the total out of 124, and the three changes to SKILL.md that would fix the most mistakes.
```

## Comparison run

To see whether the skill helps, repeat step 1 in a new chat without `SKILL.md` and compare the two scores.
