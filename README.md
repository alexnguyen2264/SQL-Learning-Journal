# SQL, Excel & Power BI Learning Journal

Notes, queries, and progress log for the **Microsoft Data Analysis with SQL, Excel & Power BI** specialization (Coursera, 5 courses, ~107 hours).

Goal: close SQL and Power BI gaps for FP&A work, then turn this repo into a portfolio of finance-flavored analysis projects.

## Progress

| # | Course | Hours | Status | Target done | Actual done |
|---|--------|------:|--------|-------------|-------------|
| 1 | [SQL Foundations](01-sql-foundations/) | 22 | Not started | 2027-01-12 | |
| 2 | [Data Manipulation and Transactions in SQL Server](02-sql-data-manipulation/) | 15 | Not started | 2027-01-22 | |
| 3 | [Data Cleaning & Processing with Copilot in Excel](03-excel-data-cleaning/) | 19 | Not started | 2027-02-05 | |
| 4 | [Advanced Data Analysis & Visualization with Copilot in Excel](04-excel-analysis/) | 24 | Not started | 2027-02-22 | |
| 5 | [Data Analysis and Visualization with Power BI](05-power-bi/) | 27 | Not started | 2027-03-13 | |

Target dates assume ~10 hrs/week from mid-December with two weeks of holiday slack, finishing ahead of the late-March goal. Adjust as you go.

**Hours logged:** 0 / 107 (update from [JOURNAL.md](JOURNAL.md))

## How this repo works

| File / folder | What goes there | When |
|---|---|---|
| [JOURNAL.md](JOURNAL.md) | One short dated entry per study session | End of every session (3 min) |
| `0X-course/README.md` | Module checklist and links to module notes | When you start a course |
| `0X-course/notes/` | One file per module, from [the template](templates/module-notes.md) | During and right after a module |
| `0X-course/queries/` | Every query you write in labs, as runnable `.sql` | As you go |
| [cookbook/sql-patterns.md](cookbook/sql-patterns.md) | Reusable patterns, organized by task, not by course | When a query is worth reusing |
| [review/flashcards.md](review/flashcards.md) | Question/answer pairs for active recall | End of each module |
| [projects/](projects/) | Portfolio projects after coursework | After course 2 and course 5 |
| [CLAUDE-PROMPTS.md](CLAUDE-PROMPTS.md) | Copy-paste prompts for quizzing and review | Weekly review |

## The loop

1. **Watch / read** the module. Write queries in the lab, save them to `queries/`.
2. **Close the video, then write notes** from memory using the template. Look back only to fill gaps.
3. **Log the session** in the journal: what you learned, where you got stuck, what's next.
4. **Add 3-5 flashcards** at the end of each module.
5. **Weekly (Sunday, 20 min):** run the quiz prompt in Claude on that week's notes, then move anything you missed back into flashcards.
6. **Commit** after every session. The commit history doubles as proof of consistency.

## Tools (all free)

- **SQL Server Management Studio (SSMS)** with SQL Server Developer or Express edition for running T-SQL locally
- **Power BI Desktop** (Windows) for course 5
- **VS Code** or the GitHub web editor for writing notes
- **Claude** for quizzing, query review, and turning notes into flashcards
