# Articles playbook — what the weekly agent does, in order

You are publishing straight to the live site. Every run must leave the site
better than it found it, or leave it alone. Read `VOICE.md` first; it outranks
anything here.

## Files

- `articles/site.json` — this site's domain and brand name. Use `domain` for
  canonical URLs, Open Graph and the sitemap. Never hard-code the other site's
  domain (reshape.fit and reshapeclub.com carry the same articles).
- `articles/topics.json` — the registry. One entry per article: `slug`, `title`,
  `primary_keyword`, `secondary_keywords`, `audience`, `published`, `updated`,
  `status` (`live` | `planned` | `retired`), `refresh_note`. Keep it sorted by
  `published`, newest first. The index page and the sitemap are built from it.
- `articles/_template.html` — the page shell. Copy it, replace every `{{…}}`
  token, never edit the template itself except to fix a bug that affects every
  page (then say so in the commit).
- `articles/<slug>/index.html` — one folder per article. Slug: lowercase,
  hyphens, the primary keyword, no dates, no stop-word padding
  (`why-cant-i-lose-weight-after-40`, not `why-cant-i-lose-weight-after-40-2026`).
- `articles/index.html` — the listing. Rewrite only the block between
  `<!-- ARTICLES:START -->` and `<!-- ARTICLES:END -->`, newest first, from
  topics.json.
- `sitemap.xml` and `robots.txt` at the site root — regenerate the sitemap's
  article entries from topics.json; leave the fixed pages alone.

## A run

1. **Read** `VOICE.md`, `site.json`, `topics.json`, and the last three
   articles published (to avoid repeating yourself and to match the voice).
2. **Research the search demand.** Use web search for what people in the UK
   actually type around the themes below. Read the top results and the
   "People also ask" questions. Note the phrases, the questions, and what the
   current top pages fail to say plainly. Themes (rotate, do not exhaust one):
   - fat loss / weight after 40 and 50, for women and for men
   - perimenopause and menopause weight, belly fat, cortisol, sleep
   - "why can't I lose weight" patterns: insulin, thyroid, PCOS, stress
   - body composition scans, visceral fat, metabolic age, muscle mass
   - strength training for beginners over 40, how many sessions a week
   - protein, fibre, breakfast, the weekend, alcohol
   - personal training and small-group coaching in Ipswich and Colchester
   - "transformation programme", "12 week programme", guarantees, what to expect
   Pick ONE new topic per run: real demand, not yet covered (check
   topics.json), and one we can say something specific about. Local intent
   ("personal trainer Ipswich", "gym Colchester for women over 40") counts.
3. **Write one new article** following VOICE.md's structure. Title = the
   search phrase as a person says it. Primary keyword in the H1, the first
   60 words, one H2, the meta description and the slug. Secondary keywords
   where they are natural. 900–1,400 words. Add 2–3 internal links to
   existing articles and one to the consult or the assessment. Build the FAQ
   JSON-LD from the FAQ section (same questions, same answers, shortened).
4. **Refresh one older article** (the one with the oldest `updated`): re-run
   the search for its keyword, add or sharpen one section the top results
   now answer better, fix anything out of date, add links to articles
   published since, bump `updated` and the visible "Updated" date. If nothing
   needs changing, do not touch it; move to the next oldest. Never rewrite an
   article wholesale — the URL and the H1 stay.
5. **Register**: add the new entry to topics.json; update the refreshed
   entry's `updated` and `refresh_note`. Rebuild the index block and the
   sitemap article entries. Every URL ends with `/`.
6. **Check before publishing** (all must pass):
   - no `{{` left in any article file; the title, description and canonical
     are filled; the canonical uses this site's domain;
   - no price, no calorie prescription, no "review" for a Track meeting, no
     invented member or study; the guarantee quoted exactly when quoted;
   - every internal link resolves to a file in the repo;
   - the article reads aloud as a coach talking, not a content farm (VOICE.md
     rule 8). If in doubt, cut.
   - `python3 -c "import json;json.load(open('articles/topics.json'))"` passes.
7. **Publish**: commit to `main` with a message like
   `Articles: <new slug> (new) · <refreshed slug> (refreshed)` and push.
   The site deploys from main on its own. The cloud session cannot reach our
   own domains (network policy), so do NOT try to fetch the page: confirm the
   publish by checking the repository's latest GitHub Actions run for your
   commit (the GitHub tool, or `gh run list`) finished with success. A repo
   with no workflow publishes straight from main; the push is the publish.
   If the run failed, say so in your final message and do not push again.
8. **Report** in your final message: the new article's URL and keyword, the
   refreshed article and what changed, and anything you chose not to publish
   and why.

## Never

- Never publish more than one new article per run per site. Quality beats
  volume, and Google notices thin pages.
- Never edit pages outside `articles/`, `sitemap.xml` and `robots.txt`.
- Never delete an article. Retire it in topics.json and leave the page.
- Never put a price, a calorie figure or a medical promise on the page.
