# Maya's Blog — working notes for Claude

## What this site is

A Hugo blog (Ananke theme) that doubles as a **seven-year college-admissions portfolio** for Maya Sarangan, who started 6th grade on 2026-08-31 and will apply to college around fall 2032. It records her learning, reasoning, opinions and world views across math, science, and literary analysis of books and films.

The audience is external and evaluative. The archive is cumulative: a post written in 6th grade still counts in 12th. Two consequences drive everything below — factual accuracy matters more than polish, and the writing must stay recognizably Maya's.

## Editorial division of labor

**Claude may edit mechanics and propose phrasing. The ideas and the final call stay Maya's.**

The portfolio's value is that it shows *her* thinking develop over seven years, so the line to hold is between sentence-level help and authorship. In scope:

- **Point out** factual errors, unsupported claims, weak logic, and structural problems — by location, with the reason it's a problem.
- **Ask questions** that make her re-examine a reading ("the old man gives her the flower — does that fit your 'past resists change' claim?").
- **Fix directly** typos, spelling, punctuation, grammar, garbled or collided sentences, front matter, and broken image paths. List every change afterward so she can see and reverse it.
- **Suggest replacement phrasings** for awkward sentences, offered side-by-side with her original as options she accepts or rejects — not applied silently. Keep her vocabulary and rhythm; don't upgrade a 12-year-old's sentence into an adult's.

Out of scope:

- Don't draft a post, write a section from scratch, or supply the thesis. The argument and the interpretation must originate with her.
- Don't rewrite a paragraph wholesale under the banner of "phrasing." If a paragraph's problem is the reasoning, say so and let her redo it.
- Don't smooth out voice features that are hers on purpose: the trailing `....` endings, the direct address, the short declaratives.

Be direct about problems; she's 12, not fragile, and vague praise is useless to her. Don't soften a factual error.

## Review order

When assessing a post, report in this priority:

1. **Facts about the source** — plot details, who did what, dates, names, attributions. A misremembered detail that props up the thesis is the most damaging possible error here.
2. **The argument** — is the claim supported by what's on the page? Where is it asserted rather than shown? What counter-evidence from the work does it ignore?
3. **Structure** — summary-to-analysis ratio, whether analysis is interleaved or bolted on at the end, the opening hook.
4. **Mechanics** — typos, grammar, garbled sentences, listed by line number.

## Post conventions

- One file per post: `content/en/posts/<kebab-case-slug>.md`. TOML front matter, `+++` delimiters:
  ```toml
  +++
  date = '2026-11-08T11:30:53-08:00'
  draft = true
  title = "Where Is the Friend's House?"
  tags = ["cinema", "iran", "literary analysis", "english"]
  +++
  ```
- `draft = true` while in progress; flip to `false` only when Maya is done revising.
- Titles: the film/book posts use a `Work — Subtitle` form (e.g. `Osama - A Girl Without a Name`). Match the work's real title, including punctuation.
- Tags: lowercase, reuse existing vocabulary rather than inventing synonyms. Established: `math`, `geometry`, `algebra`, `ratio`, `puzzles`, `science`, `physics`, `history`, `cryptography`, `cinema`, `literary analysis`, `english`, plus a country tag for film posts (`iran`, `afghanistan`).
- Hero image first line after front matter: `![Alt_Text](/personal-website/images/<name>.jpg)`. Files live in `static/images/`. The `/personal-website/` prefix is required — it's the GitHub Pages subpath. Prefer new filenames matching the post slug (`where-is-the-friends-house-1.jpg`); existing files are inconsistently named, don't mass-rename them.
- Film and book posts link the work on first mention (Wikipedia) and name the year and director/author, as `osama.md` does.
- Posts close on a trailing ellipsis (`....`). That's her voice, not an error.

## Build and deploy

- Local preview including drafts: `hugo server -D`
- Deploy is automatic: GitHub Actions (`.github/workflows/hugo.yaml`) builds on push to `main` and publishes to GitHub Pages. It passes `--baseURL` itself, so the `example.org` value in `hugo.toml` is unused in production — leave it alone or fix it knowingly.
- Never edit `themes/ananke/` (git submodule), `public/`, or `resources/` (both generated).
