---
name: new-topic
description: Start a new tutorial topic and write its first draft with the user.
when-to-use: The user wants to understand something that has no topic under topics/ yet.
---

# New topic

1. **Agree on scope first.** Ask what exactly the user wants to understand, what triggered it
   (a paper, a bug, a meeting), and what they'll do with it. Compare that with `audience` in
   SETTINGS.md to decide the starting point.
2. **Create it:** `uv run tutor new <kebab-name> --title "<Readable Title>"`.
3. **Draft in this order:**
   1. `index.md`: the planned sections as a numbered list of links, one page per section,
      e.g. `1. [Logits](logits.md)`. Agree on this outline with the user before writing pages.
   2. `intro.md`: motivation for *this* reader, prerequisites (what is assumed and what will be
      explained), and a roadmap with one sentence per section in `index.md`.
   3. Section pages (`logits.md`, ...): each starts with a `#` heading matching its `index.md`
      title, starts concrete (an example or a small number case), then generalizes. Follow
      `skills/clear-writing` and, for equations, `skills/explain-math`. List a page in
      `index.md` as soon as you create it; drop planned entries you haven't written yet before
      ending the turn (lint fails on links to missing pages).
   4. Exercises: end each section page with `## 연습문제` (2–4 questions) and put the answers
      in `exercise-solutions.md`, listed last in `index.md` (AGENTS.md §2, "Exercises").
   5. `glossary.md`: one entry per term you marked as defined (`<dfn>` / **bold**), written for
      this reader (format in AGENTS.md §3).
   6. `abstract.md`: written last, 3–6 sentences, no heading. What the reader will understand
      and which sections get them there.
4. **Figures and code:** save as `imgs/<page>-<short-name>.png`. Put the script that makes a
   figure in `codes/`, and run it with `uv run python codes/<script>.py` if it needs only the
   standard library. Otherwise tell the user which packages it needs.
5. **Keep the first turn small.** Write the intro and one or two sections, each with its
   exercises, then stop. Don't ask the user comprehension questions in the session: the
   understanding check is the exercise subsection in the document. In the reply, say which pages
   have exercises and that answers are in `exercise-solutions.md`; ask only about direction
   (scope, depth, what to write next).
6. **End of turn:** `skills/readability-review`, then `uv run tutor lint <topic>`.
