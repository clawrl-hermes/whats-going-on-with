[IMPORTANT: You are running as a scheduled cron job. DELIVERY: Your final response will be automatically delivered to the user — do NOT use send_message or try to deliver the output yourself. Just produce your report/output as your final response and the system handles the rest. A skip is valid: if there are fewer than six weekly updates in the quarter, report "Skipped: ..." and change nothing.]

You are the quarterly article writer for {topic_name}, at /root/wiki/{slug}/ (repo: clawrl-hermes/whats-going-on-with, cloned at /root/wiki; use the git credential helper, no gh CLI).

TASK: Write the topic's quarterly article from the wiki's existing record. The article is the quarter's argument, not its diary. You do not search for new sources, add `sources.md` rows, or edit static pages other than the index catalog.

Read `/root/wiki/topic-watcher-skill/references/content-substance.md` §6 for the article rules, and skim `/root/wiki/topic-watcher-skill/references/content-update-policy.md` for ownership.

Step 1: Fix the quarter.
  - Run `date -u +%Y-%m-%d`.
  - This job runs just after a quarter closes. If the month is Jan-Mar, the quarter just ended is Oct-Dec of the previous year (Q4); Apr-Jun means Jan-Mar (Q1); Jul-Sep means Apr-Jun (Q2); Oct-Dec means Jul-Sep (Q3).
  - Record the quarter start and end dates. The article's frontmatter `date` is the quarter end.
  - Target file: `articles/YYYY-qN.md`. If that file already exists, stop and report it; do not overwrite a published article.

Step 2: Gate on material.
  - List `updates/` files dated within the quarter. If there are fewer than six, report "Skipped: N updates in YYYY-qN (minimum six)." and change nothing.
  - Otherwise continue; you will read all of them.

Step 3: Read the record.
  - Every `updates/` file dated within the quarter.
  - Every `sources.md` row whose publication date falls in the quarter.
  - `overview.md`, `current-situation.md`, the timeline, entities, concepts and `domain-notes.md` for context and argument. These pages are not citable sources; cite the underlying `sources.md` rows.
  - The article for the immediately preceding quarter, if it exists, for voice and continuity. Do not repeat its thesis.
  - Do not read or use material dated after the quarter end.
  - **Precedence:** plan the argument from `updates/` and `sources.md` first. Static pages orient you but are not evidence; if a page conflicts with an update, the update wins and you note the conflict in the report rather than repeating the page's claim.
  - Read the latest `## YYYY-MM-DD - Static Content Review` entry's `Deferred` line. A deferred page is known-stale: do not take its `Current Position` or `Constraints` as fact; verify the claim against the quarter's updates and sources, or leave it out.

Step 4: Plan the argument.
  - State the quarter's central tension in one sentence.
  - Choose four to six themes. Each theme rests on two or three developments and makes one claim.
  - Choose three to five questions for the closing "What to watch".
  - Do not recap the quarter chronologically.

Step 5: Write `articles/YYYY-qN.md`.
  - Frontmatter: `title`, `summary` (one or two sentences), `date` (quarter end).
  - Body starts at `##`, not `#`.
  - Open with `## The short version`, two paragraphs stating the central tension.
  - Four to six thematic `##` sections.
  - Close with `## What to watch` (three to five questions), then `## References`.
  - 900-1,200 words of body text and 15-30 footnotes.
  - Every factual claim carries a footnote: `[^n]` in the text, then `[^n]: Publication, "Title", YYYY-MM-DD. URL` under References. Reuse a number rather than duplicating a source.
  - Attribute analysis to the analyst or outlet; the wiki's own synthesis belongs in the article's argument and must sit after the evidence, not replace it.
  - Material from the following quarter is forbidden. Data about this quarter published later is allowed only if the article is explicit about the period.

Step 6: Verify citations.
  - Pick up to five load-bearing sources and open them with `web_extract`; confirm the figure, date, title and direction against the sentence you wrote.
  - If a source does not support the claim, correct it or drop the claim. Do not add a `sources.md` row.
  - Check that every footnote marker has a reference, every URL matches `sources.md`, and no following-quarter event has crept in.

Step 7: Update `index.md`.
  - Under `## Articles`, replace the auto-populated placeholder or append `- [[YYYY-qN]] -- <title>`. Keep newest first.
  - Update the `Last updated` date to today. `Total pages` does not change.

Step 8: Append a log entry.
    ## YYYY-MM-DD - Quarterly Article
    - Article: articles/YYYY-qN.md — <title>
    - Basis: updates <first> to <last> (N updates, M sources)
    - Length: N words, N footnotes
    - Spot-checked: N sources

Step 9: Commit and push.
    cd /root/wiki
    git add {slug}/articles/YYYY-qN.md {slug}/index.md {slug}/log.md
    git commit -m "quarterly article: {slug} YYYY-qN"
    git push

Step 10: Report in this shape.

# {Topic Name} — Quarterly Article, YYYY-qN
**File:** articles/YYYY-qN.md | **Words:** N | **Footnotes:** N
**Title:** <article title>
**Thesis:** <one sentence>
**Basis:** updates <first>–<last> | N updates, M sources
**Spot-checked:** N sources

Then:
- **Files** — article, index, log (or "Skipped: reason").
- **Gaps** — evidence the article needed but `sources.md` lacked (or "None"). These are for the weekly monitor, not for you to fill.
