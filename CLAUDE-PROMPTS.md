# Claude Prompts

Copy, paste, and fill in the brackets. Paste the relevant notes or files below the prompt.

---

## 1. Weekly quiz (Sunday review)

> Quiz me on the notes below. Give me 8 questions, one at a time, and wait for my answer before moving on. Mix three types: (a) write a query from a plain-English business question, (b) predict the output of a short query, (c) find the bug in a query. Use a finance setting (GL actuals, headcount, cost centers) where it fits. At the end, list what I missed so I can add it to my flashcards.
>
> [paste this week's module notes]

## 2. Review my query

> Review this T-SQL query. Tell me (1) whether it returns what I intended, (2) any edge cases it gets wrong (NULLs, duplicates from joins, date boundaries), and (3) a cleaner way to write it if there is one. Don't rewrite it unless I'm wrong; explain first.
>
> Intent: [what the query should return]
> ```sql
> [query]
> ```

## 3. Explain it differently

> I just finished [module topic] and [specific concept] isn't clicking. Explain it using a finance example, then give me one small exercise to check I've got it.

## 4. Notes to flashcards

> Turn these notes into 5 flashcards in the format `question ;; answer`. Make the questions require recall or writing a query, not yes/no. Focus on what I'd most likely forget.
>
> [paste module notes]

## 5. Practice set with sample data

> Create a small T-SQL script that builds and populates 2-3 related tables for [topic, e.g. headcount by department and month]. Then give me 6 practice questions that use [concepts from this module], increasing in difficulty. Don't give answers until I ask.

## 6. End-of-course check

> Here are all my notes for [course name]. Give me a 15-question test covering the whole course, then score me and tell me which modules to revisit.
