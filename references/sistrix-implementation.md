# SISTRIX implementation parts (§7–§9, §12, §13, §15)

Part of the **sistrix-tracking-strategy-builder** skill (CC BY 4.0 — Eoghan Henn and contributors). This file holds the SISTRIX-specific part of each section; the platform-agnostic rules are in the core skill `ai-visibility-tracking-strategy-builder`, which must be loaded alongside. Section numbers are global across the skill family — the section map in `SKILL.md` says where each § lives.

**Load trigger:** Read the core file for a section first, then the matching part here — before the first SISTRIX read of an Intake step (§8), before sizing any prompt budget (§9.1), before fixing the market scope (§9.2), before authoring or validating a CSV (§9.4, §9.7, §12), and before any Analyse read (§13).

**Contents:**

- 7 — Intake-state fields
- 8 — Intake: tracker reads, the UI branch without API reads, known API gaps, the fixed prompt pool and topic research as sources
- 9.1 — Prompt volume: the update-quota budget formula, daily vs weekly, the crawl-history run rate
- 9.2 — Market scope: the country and language lists, and the check timing
- 9.3 — Competitor configuration and the alias pass
- 9.4 — Tag taxonomy: the tag-position convention and tag naming
- 9.7 — The brand-mention tag
- 12 — Write: the CSV import contract, upload settings, the import dialog's country caveat, changing a prompt's market, removing prompts (UI-only), verification (API re-read plus the UI flag-and-language check)
- 13 — Analyse: what the API serves for tracker prompts, what it cannot, the two UI routes to per-answer visibility, event-impact reads and the prompt history module, the whole-project Changes panel, the prompts filter by cited URL or domain, and why the UI reads stay out of scheduled runs
- 15 — SISTRIX gate items

**Verification note.** Every platform fact below was observed at last
verification. SISTRIX iterates; before relying on a format, a limit or a
tool behaviour, confirm it against the live upload dialog or a control
call, and report drift so the entry can be updated.

---

## §7 — SISTRIX implementation: intake-state fields

Extend the core §7.2 `platform:` block with:

- `tracker_hash` — the AI tracker's opaque id from `ai_tracker_overview`;
  discovered, never guessed (`sistrix-mcp`, Mental model).
- `upload_settings` per market: `language`, `country`, `engines` (list),
  `frequency` (`daily` | `weekly`). These are set in the UI at upload time,
  are invisible in the CSV and are not returned by the API either, so the
  intake state is the only written record — and the UI by-prompts view
  (§12, Verification) is the only place the country and language actually
  applied can be read back per prompt.
- `quota`: `monthly_updates`, `reserved`, `user_requested`, `remaining`,
  `last_read_on` — read off the projects list, arbitrated by the billing
  tooltip where the printed figures disagree (§9.1), because the plan's
  capacity is not exposed by the API — plus `period_start`, `period_end`
  and `run_rate` (updates per day, steady state) from the crawl-history
  page (§9.1).
- `brand_mention_tags`: the three tag strings used for the §9.7 split.

---

## §8 — SISTRIX implementation: intake reads

### Tracker reads (Ring 1 — the platform's own data)

- `ai_tracker_overview` — list trackers (hash + name). Call first; hashes
  are opaque and the AI-tracker hash space is separate from Optimizer
  project hashes.
- `ai_tracker view=prompts` — the current prompt inventory with
  `brand_found`, `avg_pos`, `tags`, `models`. **Dedupe by prompt string
  before counting** — at high `limit` the response can repeat prompts with
  `tags:[]` and a reduced model slice (`sistrix-mcp`, `ai_tracker` note).
  Project state: zero rows = new tracker; rows present = existing project,
  the disposition framework (core §10) applies.
- `ai_tracker view=competitors` — the configured competitor roster with
  visibility index, mentions and prompt counts. An **all-prompts
  aggregate** (§3.1 in `SKILL.md`).
- `ai_tracker view=sources_domains` / `sources_urls` — the domains and
  URLs the engines cite for the tracker's prompts; the source-authority
  input for core §13 and §14.

### Without API reads — the UI branch

Where the client permits no SISTRIX API or MCP reads (core §8.1,
`permitted_read_routes`), Ring 1 runs on what the client reads off the
tracker in the SISTRIX UI and supplies: the prompt inventory with tags,
country flag and language from **prompts → by prompts** (§13), and the
competitor roster and cited domains and URLs from whichever tracker
views show them (not mapped here; ask the client to name the view).
Whether a view offers a file download is not recorded either: ask for the file where the view has one, otherwise a
copy of the table with its period and page count named (both views
paginate, §13). Ask in one message, naming the read each item replaces,
and record which one fed each field. Every later read — the loop
refresh, verification (§12) and Analyse (§13) — waits on the same
supply, and a scheduled run on this route takes no reads at all.

### Known API gaps — say so when asking the user

| Field | What the API gives | Gap |
|---|---|---|
| Plan quota (monthly updates, reserved, user-requested, remaining) | nothing | Read the four figures printed on the projects list, using the billing tooltip to arbitrate disagreements (§9.1), and record them; ask the user for the plan's update allowance if the UI is not reachable. |
| Upload settings (language, country, engines, frequency) of an existing tracker | not returned per prompt — the `view=prompts` row is `{prompt, brand_found, avg_pos, tags, models}`, with no country and no language field | Ask the user, or read the tracker's settings page; record in intake state. For the country and language actually applied to each prompt, read the flag and language column in the UI by-prompts view (§12, Verification) — an API re-read cannot verify them, and passed while two markets ran a week under the wrong country. |
| Per-prompt answer text for tracker prompts | `ai_prompt_answers` serves only the global prompt pool — a tracker prompt returns `SISTRIX API Error (1000): no result` | Expected, not a defect. Qualitative reading of tracker answers happens in the UI; the API gives presence, position, tags and sources. |
| Per-country entity counts | `country` filter can silently no-op | A per-country value identical to the all-countries aggregate is a fallback artefact, not data (`sistrix-mcp`). |
| Per-answer visibility (executions naming the brand) | `ai_tracker view=prompts` gives `brand_found` (a per-question presence flag over a window the API does not expose) and `avg_pos`, and **no execution counts** | Not derivable from the API. Take it from the UI by-tags view with the period selector (§13) and state the window. Never substitute a `brand_found` tally (core §13.5). |

### The fixed prompt pool as an intake source

SISTRIX's pre-built AI Visibility Index runs a very large fixed prompt
pool. It is not customisable, but it is an intake source (core §8.5,
"existing AI visibility data"): `ai_check view=prompts` with the brand or
domain returns pool prompts on which it is already mentioned, and
`ai_check view=competitors` the brands named beside it — check that list
for topical concepts before treating it as a competitor list. Use them to
seed the discovery prompts and the competitor shortlist; never copy pool
prompts into the tracker unfiltered — they are not authored against the
brand's demand data.

The older names `ai_entity` (per-entity views, now `ai_check`) and
`ai_top` (global Top-N sources and brands) are not on the MCP surface at
last check, and `ai_top` has no equivalent there (`sistrix-mcp`,
name-mapping table). Resolve any name against the live schema before
the call — the *intake source* is real whatever the tool is called.

### Topic research as an intake source

`ai_topicresearch` serves SISTRIX's topic database, and SISTRIX presents
it as a route to tracker prompt sets. It is a second intake source beside
the pool, run as a funnel that the user steers:

1. **`view=overview`** for each seed keyword: topic count and the
   journey-stage and intent mix. It **ignores `country` silently** — the
   same keyword with and without one returned identical payloads at last
   verification — so it cannot confirm coverage in one market; zero topics
   means the database does not cover the term yet (try the parent term),
   not that nobody asks.
2. **`view=list`** filtered by `journey_stage` or `intent` and by
   `country`. The schema states 1 credit per returned topic, so agree
   `limit` with the user first.
3. **A relevance pass, then the user selects the topics.** The keyword
   match was a substring match at last verification, so a list carries topics where the term
   only appears inside another word or name — a "rope" seed returns
   "europe" travel topics.
4. **`view=topic`** per selected topic, **passing the same `country` the
   list call used**. The parameter is not optional here: a `topic_label`
   from a country-filtered list answers error 6000, "entity not found",
   without it, which reads as a bad label rather than a missing argument.
   Omitting `country` anywhere in this funnel selects Germany, so a funnel
   that filters the list by market and then drops the country on this call
   works for Germany and fails for every other market. The per-model
   prompt library,
   plus `unasked_questions` and `next_likely_prompt`, which are a second
   prompt source in their own right, and `brands` (the topic's leading
   brands), an input to the competitor roster (§9.3) — sparsely populated,
   so an empty `brands` is no evidence the topic has no leaders. Its credit cost is not stated in
   the schema; state it to the user only as SISTRIX documents it, and
   say so where it is not documented.
5. **Filter every row before it enters the set:** drop brand-naming
   prompts unless they are wanted for the branded cohort, keyword
   strings that are not conversational prompts, broken placeholders and
   duplicates of the existing set; check each row's market, since a
   country-filtered list can return a topic from another market.
6. **Author the survivors into the §12 CSV** with this skill's tags —
   topic-view prompts arrive lowercase and untagged — and against the
   brand's demand data, like any other candidate.

Never copy a topic library into the tracker unfiltered. The route skews
informational (observed on one test set at last verification):
commercial and provider-selection questions rarely came back, so the
commercial cohort still needs its own authoring (core §9.9).

**Query-fanout harvest (core §8.2 Step A).** SISTRIX does not expose the
engines' fanout sub-queries. Run the harvest through any engine or tool
that does, or fall back to the pool's `ai_check view=prompts` or a
topic's `next_likely_prompt` as the adjacent-question signal.

---

## §9.1 — SISTRIX implementation: the update-quota budget

SISTRIX prices custom tracking in **updates**: one prompt × one engine ×
one run consumes one update from the account's monthly allowance. The
prompt budget the core's allocation methods distribute is therefore a
derived number:

```
max_prompts = total_updates / (engines × runs_per_month)
```

where `total_updates` is the monthly allowance, `engines` the number
selected at upload, and `runs_per_month` ≈ 30 for daily, ≈ 4 for weekly
tracking. Size the budget from this before any allocation; a set authored
to a headcount the quota cannot carry is cut at upload, not at authoring.

**Daily vs weekly.** Daily tracking costs roughly seven times the quota of
weekly tracking for the same prompt set. Unless intra-week movement is
strategically important (a launch, a campaign, a reputation event),
recommend weekly for custom prompts: the saving buys engines, markets or
seasonal coverage on the same allowance. State this in the sign-off as an
override-able recommendation (core §4.5), not a rule.

**To test whether daily is worth it, run a subset daily for two to three
weeks and subsample it; never compare daily markets with weekly markets.**
The tempting test — leave some markets on daily and others on weekly, then
compare — is confounded and cannot answer the question: frequency is fully
entangled with market and with prompt set, so any difference between the two
groups is equally explained by the markets differing. The daily data already
contains the weekly case. Two reads off one daily subset settle it:

- **Subsample one run per week** from the daily series and compare that
  subsample against all runs. If the weekly subsample tells the same story,
  the extra runs are buying nothing that the reporting uses.
- **Measure the flip rate** — how often a prompt × engine result changes
  between consecutive runs. A low flip rate means daily is resolving noise
  the deliverable will smooth away anyway; a high one means weekly would
  miss real movement.

Pick the daily subset to be representative of the set as a whole (a slice of
each category, not one category), and run it long enough that the weekly
subsample has three or more points. The per-run series come from the prompt
history module (§13), one module read per prompt × engine: its rules on
empty responses and engine ids apply. Core §12.7 holds the platform-agnostic
form of this rule and the uneven-evidence consequence of having already run a
mixed-frequency setup.

**Reading the quota — the projects list first, the tooltip to arbitrate**
(verified at last check). The projects overview prints four labelled figures
directly: package allowance, reserved, user-requested and remaining. That
is the cheap read and it comes first. The billing tooltip on hovering the
quota values reads `consumed + forward_reserved + remaining = total` and
remains the arbiter when the printed figures disagree with each other —
they can: allowance minus reserved can overstate remaining by several
hundred updates. The main dashboard figures also lag or round
inconsistently. Record all four numbers with a date in the intake state,
and re-read after any change — frequency or tracker-count changes take on
the order of tens of minutes to propagate.

**The third read — the crawl-history page, for the period and the run
rate** (observed on one account at last verification). The projects list
and the tooltip say how much is left in the current payment period, but
not when the period ends or what the existing trackers consume, so
remaining alone cannot size a recurring budget. The projects list's "Show
complete list" link opens the crawl history
(`/monitoring/prompt-crawl-history`): a per-day table of manual,
automatic and total updates covering the whole payment period, with
future days shown as "-". Read two things off it:

- **The period bounds** — the first and last day of the table. They say
  how many days of the current period a new tracker would still consume.
- **The steady-state run rate** — the existing trackers' consumption per
  day, averaged over whole weeks, since a weekly tracker shows as a spike
  on its run day. The automatic column is the recurring part; add manual
  runs only where they recur.

**Recurring headroom = package − steady-state run rate over one period,
never this period's remaining.** Remaining is one period's leftover, not
a recurring rate, and a new tracker is a recurring commitment. For example, a package of 10,000 updates a period, with
existing trackers averaging 200 a day over whole weeks, leaves about
10,000 − 30 × 200 = 4,000 updates a 30-day period for new prompts, whatever
remaining reads mid-period. Feed that headroom, not remaining, into the
`max_prompts` formula above.

**Deriving the per-prompt reservation rate from an existing tracker**
(verified at last check). Where the account already has one configured
tracker, divide its reserved updates by its prompt count and the rate
falls out directly, with no change to the account: for example, 1,600
reserved for 80 prompts is 20 updates per prompt per month, which is
arithmetically consistent with weekly runs on four engines and
inconsistent with daily runs on any engine count. Free, instant, and it
also cross-checks the engines and frequency an existing tracker is
actually running (`SKILL.md` §4.9), which the API does not return. Try
this before the delta technique below. Where the new-project import flow
is used, its cost line ("N prompts with M AI updates") gives the same
rate before anything is created: M / N is the per-prompt monthly cost
(prompts × engines × days in the month for daily).

**Before/after delta technique** when the plan terms are unclear and no
configured tracker exists to divide: note reserved and remaining; change
one thing (remove one tracker, or switch one tracker from daily to
weekly); wait for the recalculation; note the new values; the delta is the
quota cost of that item, and solves for how many prompts at which
frequency the allowance supports. It costs a change to the account, so it
is the fallback, not the default.

---

## §9.2 — SISTRIX implementation: market scope

**The country list and the language list are two separate constraints, and
the import path is narrower than the manual one** (verified at last check —
re-open both dialogs before relying on the lists; menus change without notice):

| Path | Countries offered | Prompt languages offered |
|---|---|---|
| **Import CSV** dialog | the dialog's own list, at last verification longer than eight countries plus All — re-read it | German, English, French, Italian, Spanish |
| Manual **Add prompt** panel | ~50 countries, including Belgium, the Netherlands and Sweden | German, English, French, Italian, Spanish |

Three consequences for the market scope decision, all of which have to be
taken **before prompts are authored**, not at upload:

- **A market whose language is not one of the five cannot be tracked at
  all**, by either path. Core §9.2's "flag and discuss fallback with the
  user before proceeding" applies, and the realistic fallbacks are: track
  that country in one of the five languages and label the prompts as a
  proxy for the market, or drop the market and say so in the sign-off.
- **A supported language in an unsupported import country is
  manual-panel-only**, and the manual panel is expensive: one prompt per
  submission, tags typed by hand each time, and a background-processing
  wait between submissions. Price it in prompt count before committing —
  a market entered this way earns a deliberately smaller set.
- **Bulk markets are the import dialog's countries.** Anything outside them
  is a cost or an impossibility, so the market list in the strategy is
  checked against both lists above as a pair (language *and* country, for
  the path that will actually be used) before a single prompt is written.
  A set authored for a pair the tool cannot take is wasted work that only
  surfaces at upload.
- **The import dialog's country selection is not reliably applied —
  verify it per import, never assume it.** In one account, files imported
  with a non-default country selected (the hidden form field confirmed the
  selection before submit) landed on the country implied by the file
  language: English on the United Kingdom, German on Germany. A later
  re-check found the selection applied: imports with USA and English
  selected, one of them through the new-project flow, kept the US flag
  after the first run. So the "import derives country from language"
  hypothesis holds at most for some country and flow combinations. The
  manual panel did set a non-default country correctly (§12). Until the
  pattern is known, price every pair other than **language–default-country**
  as an import plus a flag check after the first run (and a manual
  re-entry if the flag is wrong), or as manual-panel work. Record which
  the plan assumes.

SISTRIX iterates on both lists; re-read them in the live dialogs at the
start of any market-scope discussion and update the table above.

---

## §9.3 — SISTRIX implementation: competitor configuration

The tracker holds a competitor roster (`ai_tracker view=competitors`).
Configure the core's curated shortlist there; assortment brands (core
§4.6 / §9.3) are **not** roster competitors — carry them as a tag.

**Where it is configured** (verified at last check): **per project** — the
settings page of the individual project, not an account-wide list. That
page holds two things: the **own-brand recognition list**, which takes
multiple spellings and aliases for the tracked brand, and the competitor
slots. Fill the recognition list before reading any mention number: a
brand written more than one way is otherwise counted as itself under one
spelling only. Still **not confirmed**: whether the roster applies to
custom prompts, the fixed pool or both — verify during the competitor
step and record the answer in the intake state.

**Enter names and spellings by clicking the add control, never Return,
and re-read the saved list after each competitor** (observed on one
account at last verification). Return in a brand or competitor field
submits the whole settings form, and the typed text can end up appended
to the existing value (a brand saved as its name twice, run together).
**Save new competitors before adding their spellings.** An alternative
spelling added to a competitor that had not been saved yet replaced its
primary name; with Save between typing the names and adding spellings,
the primaries held. If a primary was replaced, re-star the right spelling
in the badge menu ("Choose primary spelling"). Neither failure shows an
error, so only the re-read catches it.

**Alias pass (core §9.3).** The own-brand recognition list takes the
full output of the core's alias pass — acronym, hyphenation and spacing
variants, declined forms, legal-form suffix, other-language names.
Competitor slots take alternative spellings too (verified at last check):
each slot holds several (a retailer under its brand, its domain and its
lower-case form), added through the competitor's badge → Alternative
spelling → confirm. Without them a competitor's acronym or declined form
can surface as an entity of its own. How SISTRIX matches (case,
substring, whole word) is undocumented, so the list is the only control.
The core's post-first-run positive control reads here as: open the
tracker's environment view in the UI and look for a roster brand listed
under two spellings, then check `brand_found` on every branded prompt in
`ai_tracker view=prompts` (observed at last verification on one tracker:
a nominative-only list produced both failures within a week of runs).
For a per-answer check, open one answer in full (the magnifier on a
history row in the prompt detail panel): its Brands panel labels each
detected entity "Own brand" or "Competitors" and highlights the matched
string in the answer (observed on one account at last verification).

**The five rendered slots are a default, not a ceiling.** The settings
page pre-renders five competitor slots beside an "Add competitor"
control, and more can be added. Do not argue for a small roster from slot
scarcity — the argument is false and the add control sits next to the
evidence disproving it. The roster stays small on the methodological
grounds the core already gives: a curated handful yields cleaner share of
voice than a sprawl, and assortment brands belong in tags either way. The
recommendation was correct while its stated reason was wrong, which is
exactly the case that does not push back — check the reason, not only the
conclusion.

Sister brands cannot be flagged natively; use a naming convention in the
roster name and note it in the sign-off.

---

## §9.4 — SISTRIX implementation: the tag-position convention

Tags are the only grouping field, flat strings, no hierarchy. The core's
cardinality rule resolves to the "one multi-valued field only" shape, so:

- **First tag = the commercial category** (the core's container), on
  every row, identical spelling across the file and across markets. This
  is the budget container and the dashboard grouping; nothing in the
  format enforces it, so the §15 gate checks it.
- **Second and later tags = cross-cutting dimensions**: the brand-mention
  tag (§9.7, mandatory), funnel stage, intent, seasonality, geographic
  intent, price tier, `regulatory:restricted`, `signal:` dispositions.
  Use the core's namespaced vocabulary (`funnel:`, `intent:`, `type:`) so
  additive tags cannot collide with the one-and-only-one dimensions.
- **Hard ceiling: 250 tags per project** (verified at last check). The
  core's 15–25 tag guidance sits far inside it for a single-market
  project, so the ceiling only bites where tag count multiplies —
  many markets in one project, or per-brand and per-category tags used
  together. It does not bite at all where each market's category tags are
  held identical by convention (§9.4 above), which is one more reason to
  hold that convention.
- **Sprawl discipline** (core §9.4): a tag applied to nearly every prompt
  discriminates nothing.
- **Tag naming is case- and whitespace-sensitive in the export**; hold one
  spelling per tag across the whole file and across markets — the same
  category must carry the same tag in every language file so cross-market
  comparison works.
- **Never put an ampersand in a tag name — spell it "and"** (verified at
  last check). `&` is legal in the CSV and in the data model, and the tag
  is created normally, but the UI's multi-select tag filter
  HTML-entity-encodes the ampersand before URL-encoding it, so any tag
  containing `&` matches nothing and is **silently dropped** from the
  selection. The failure shape: an "everything except the branded tag"
  selection on a sources report applies only the ampersand-free tags and
  returns a fraction of every unfiltered count — a smaller, plausible
  number, not an error. So write `home-and-garden`,
  `brand-and-competitive`, `food-drink`; keep tag strings to letters,
  digits, spaces and hyphens generally, since a name that is legal in the
  data model can still be unreachable through the interface. The read-side
  tell and the single-tag URL workaround are in `sistrix-mcp`
  ("AI visibility — branded vs discovery").
- **Get tag names right at authoring time; a later rename costs the
  tag-level trend.** SISTRIX has no rename function. The working procedure
  is add-new-tag then remove-old-tag over the tag's prompt list, and in the
  removal dialog every tag present in the selection is pre-ticked, so a
  careless confirm strips the prompts' other tags too. Worse, tag-level
  history does not follow: the old tag survives in the by-tags view as an
  unnamed row carrying its accumulated executions, and the per-tag time
  series is split at the rename date (per-prompt history is untouched).
  Renaming a handful of tags is also tens of manual browser actions. This
  is why the naming rules above are a Write-step gate (§15) and not a
  cleanup task.

---

## §9.7 — SISTRIX implementation: the brand-mention tag

Carry the core's three-way split as one tag per prompt in a dedicated
namespace: `type:branded` (tracked brand named), `type:competitor`
(another brand named, tracked brand not), `type:unbranded` (nobody named).
Exactly one per row. Reporting then works as in §13 below: the brand's
own presence is computed from `ai_tracker view=prompts` filtered by this
tag after deduping; the aggregate competitor view cannot be filtered by
it, so any competitor ranking from that view is quoted with the caveat.

Where the core's §9.7 splits the middle cohort by class (suppliers vs
rival retailers, disjoint), keep `type:competitor` as the one `type:` tag
and add the class as a further tag, `other-brand:supplier` or
`other-brand:rival`, after the category in the second-and-later positions
(§9.4). Each class is its own report row: split the deduped
`ai_tracker view=prompts` rows of `type:competitor` by the class tag. A `type:competitor` row without a
class tag is valid only for an entity that genuinely is both.

---

## §12 — SISTRIX implementation: Write = CSV upload

### The import contract (verify against the live upload dialog)

**CSV is the contract, not one option among two** (verified at last check;
a later re-check should retry a small XLSX before ever recommending it).
The upload dialog offers "CSV or XLSX". **XLSX does not work**: on test,
the XLSX file broke and the equivalent CSV parsed. Do not recommend XLSX
on the reasoning that a delimiter-free format is structurally immune to
the quoting defects this contract exists to prevent — that reasoning is
sound and the conclusion is wrong. An argument from structure predicts
which failures are impossible, never that a path works at all; where a
verified path and an advertised-but-unverified path both exist, the
verified one is the default and the burden of a live test falls on the
challenger. If a future run does test XLSX, do it as a two-row smoke test
before any real delivery, and report the result.

The dialog's **"List" import path reads from stored SISTRIX list
objects**, not a paste box, so it is not an authoring route either.

- **Delimiter:** semicolon (`;`).
- **No header row** — data starts on line 1.
- **Fields:** `"prompt text";"tag1";"tag2";"tagN"` — prompt first, then one
  or more tags, all values quoted.
- **Tags are flat strings** — no hierarchy, no special characters observed.
- **Per-row tags in the file are authoritative** (verified at last check).
  When an attached file carries tags, the dialog's own tag field
  disappears, so a per-prompt taxonomy is buildable in a single import —
  the tags are not forced batch-level. Country, language, model and
  frequency remain batch-level UI settings.
- **900 characters per prompt** (verified at last check). Check the longest
  row before upload.
- **Language and country are not in the CSV** — selected in the UI at
  upload, applying to the whole file. **Engines** and **run frequency**
  are also chosen at upload, not per prompt.
- **The dialog's country selection is not reliably applied.** In one
  account, imported prompts — new texts and re-added ones alike — landed
  on the country implied by the file language (English → United Kingdom,
  German → Germany) regardless of the country chosen, across two upload
  rounds; a later re-check found imports with USA selected kept the US
  flag.
  Consequence: for every prompt whose market is not the
  language's default country, check the flag after its first run (§12,
  Verification), or route it through the manual **Add prompt** panel,
  which did apply the selected country (below). §9.2 holds the
  market-scope consequence.
- **The new-project import previews each prompt's flag before creation**
  (observed on one account at last verification). In **Create new
  project → Import CSV**, after "Add N prompts" the form lists every
  imported prompt with a country flag and language code, plus the monthly
  cost line (§9.1), before the project exists. Read the preview against
  the upload settings before creating; it does not replace the
  post-first-run check.
- **The dialog's country and language menus are not the same menus the
  manual panel offers** (verified at last check): the countries are the
  dialog's own list — at last verification longer than eight plus "All",
  so re-read it rather than trusting any recorded list — and the languages
  five (German, English, French, Italian, Spanish). §9.2 above holds the
  full comparison and the strategy-time check; by the time a CSV exists,
  an unsupported pair is already wasted authoring.
- **Record the run frequency per file in the handover.** The UI gives no
  way to read an existing batch's frequency back afterwards, so the
  handover note and the intake state are the only record (§7).
- **One CSV per language–country pair.** Name files by market
  (`<brand>-prompts-en-gb.csv`, `<brand>-prompts-de-de.csv`); the same
  file tracks across every engine selected at upload.
- **Encoding:** UTF-8; check for character corruption in non-English
  files.
- **No semicolons inside prompt text** — they break the parser. Rephrase
  the prompt rather than escaping.

Example rows (illustrative, running-shoe retailer):

```
"Best running shoes for flat feet";"Running Shoes";"funnel:consideration";"intent:commercial";"type:unbranded"
"Are Brand X trail shoes good for beginners";"Running Shoes";"funnel:decision";"intent:comparison";"type:competitor"
"How much do running shoes cost";"Running Shoes";"funnel:awareness";"intent:informational";"type:unbranded"
```

### The manual panel as a fallback path

For a language–country pair the import dialog does not offer but the
manual **Add prompt** panel does (§9.2), the prompts go in one at a time.
Budget for it and warn the user before authoring, because three panel
behaviours make it slower than it looks (verified at last check):

- Tags are typed in per prompt — the CSV's per-row taxonomy has to be
  re-entered by hand for every row.
- After each submission the **"Add prompt" button becomes "Filter now"**
  until background processing finishes; the next prompt waits on it.
- The panel **resets on every open** — Germany, German, no models ticked,
  Daily — so country, language, engines and frequency must be re-set for
  each submission. A missed reset silently files the prompt under the
  wrong market or the wrong frequency.

Against that cost, one thing the panel did where the import did not in
one account: **it applied the selected country** — a prompt entered
manually with a non-default country carried that country's flag
afterwards. So the panel is not only the fallback for pairs the import
dialog does not list; it is the route that has not yet failed for a
non-default-country prompt.

### Changing a prompt's market

**Delete-and-reimport of the same prompt text does not change its
market** (observed at last check, one account). When prompts running under
the wrong country were bulk-deleted and the same texts re-imported with
the correct country selected, they reappeared with the **old country flag
and the old execution history** — the platform keys prompt identity on the
text and revived the earlier records. Two mechanisms were in play and the
second explains the first: the import did not apply the country selection
even to never-before-seen texts in that account (above), and a re-added text resurfaces
its previous record. Either way the correction did not happen, and the
revived records carried their pre-deletion executions into the current
window as if nothing had been touched. To change a prompt's
market: delete the wrong-market prompt, re-enter it through the manual
panel with the correct country, and check the flag after the first run.
Generic form: when a platform deduplicates on content, deleting and
re-adding the same content may resurrect the old object with its old
settings — verify a setting change on an object the platform has never
seen before, not on a re-added one.

### Removing or editing prompts

**Removal is UI-only** — the MCP exposes no delete, and there is no undo.
The bulk path, as observed at last verification on one tracker: project
→ **Prompts** → **by prompts** → tick the row checkbox → the sticky bar
"Choose the action…" → **Delete selected prompts** → a side panel lists
the selected prompts **per AI model**, one checkbox per engine, so a
prompt can be removed from some engines and kept on others → **Delete**.
No browser confirm dialog follows the button.

Gotchas met on the way (same observation):

- The list paginates at 25 rows, and the pager sits under the "Finished
  analysing" toast until the toast is closed.
- Coordinate clicks on the sticky action bar landed on the row beneath
  it and opened the prompt detail panel; a scripted click on the menu
  item "Delete selected prompts" worked first time.
- The row checkbox's value is the prompt hash. Read it to confirm the
  selection before deleting — it is the only reliable identity check on
  the page.

Verify afterwards by re-reading `ai_tracker view=prompts` (dedupe first):
the count has dropped by the number removed and the removed texts are
absent. Reporting consequence: the first reading after a removal starts
from the first run after it — a window that spans the removal averages
two different prompt sets. Log the removal — texts, engines, date — in
the strategy document's upload log beside the upload settings (§16), so
the next Analyse knows where the series restarts.

### Wave order

There are no API writes, so the core's wave ordering collapses to: (1)
configure the competitor roster in the tracker (§9.3); (2) upload the
prompt CSV per market with the recorded upload settings; (3) for existing
projects, apply the disposition framework's removals and retags in the
tracker's prompt list first, then upload the additions — the CSV adds
prompts, it does not replace the set.

### Verification (core §12.5)

After upload, re-read `ai_tracker view=prompts`, dedupe, and reconcile:
prompt count per first-tag category equals the approved allocation; every
row carries exactly one `type:` tag; no prompt lost its tags in transit
(a `tags:[]` row that is not a duplicate is an upload defect). Record the
result as the verification log (core §12.6) and the upload settings used.
**The reconcile against the CSV is case-folded:** `ai_tracker
view=prompts` returns the prompt text lowercased (observed on one tracker
at last verification), so fold case and trim on both sides before
matching, or every mixed-case prompt reads as missing.

**Order the checks by read path: API first, UI once it catches up.**
After "Add N prompts" the API listed the new prompts with their tags and
engines within minutes, while the UI prompt list still showed the old
total (observed on one account at last verification). The lagging UI is
not a failed import. Run the API reconcile first, then the UI step below
once the UI count matches the API's, or after the first run. While the
import is processing the add button reads "Filter now"; wait for it to
clear before a second import.

**Then the mandatory UI step: check every new prompt's country flag and
language against the recorded upload settings.** The API row is `{prompt,
brand_found, avg_pos, tags, models}` — it carries **no country and no
language**, so the re-read above verifies exactly the fields the CSV
carried and is structurally blind to the settings the CSV did not. That
is not a theoretical gap: the API verification passes while the UI shows
prompts flagged with the account-default country and language, and every
run until someone looks measures the wrong market. Mechanics, as observed
in one account at last check:

- **Where:** the tracker's prompts area, **prompts → by prompts**, at
  `ai.sistrix.com/monitoring/<hash>/prompts-grouped/tags/tags/lang/all/period/<p>`.
  Each row shows the prompt, a country flag icon and a language-code cell.
- **Reading the flag programmatically:** the flag is an inline SVG sprite
  whose `viewBox` y-offset selects the country. The offsets are not
  documented and are not a lookup table — read the offset of one known
  prompt per market before trusting any, and prefer the visible flag or a
  hover title where the page offers one.
- **Pagination:** page links are hidden `span.page-lnk-N` anchors that
  exist only near the current page, so loop to the highest available `N`
  and repeat until no higher one appears; a single-page read of a
  multi-page list silently passes the unread prompts.
- **Read it by clicking, not fetching.** A GET of the view's URL or of the
  module behind it returned the page shell without rows (observed at
  last verification). Click each page
  anchor in the open page and read the table rows' cell text after each
  page loads; run the loop detached from the tool call (started in one
  call, its collected rows read in a later one), since a full list can
  take longer than one call allows.
- **What else the row carries:** a **Visibility score** (share of
  executions naming the brand) and **Executions** for the period in the
  URL — the per-answer figures §13 needs, without going through the
  by-tags route.
- **Newly added prompts are invisible in the period views until their
  first run.** A prompt uploaded minutes ago does not appear in a 7d or
  30d by-prompts list (the list appears to show only prompts with runs in
  the window), so an immediate post-upload check passes vacuously. A view
  that lists unrun prompts had not been identified at last check; until
  one is, run the flag-and-language check **after the first run** and
  treat it as blocking for the first Analyse — a wrong market found then
  costs one run, found at the first report it costs the window.

Record the check (view, period, number of prompts checked, any prompt
whose flag or language disagreed with the upload settings, and the fix
applied) in the verification log. The first Analyse waits for the first
complete run at the chosen frequency (§4.12) — and for this check, which
is a UI read and so runs in an attended session (§13).

---

## §13 — SISTRIX implementation: Analyse reads

Read `sistrix-mcp` "AI visibility — branded vs discovery" before reporting
any number, then:

(Without API reads — §8, "the UI branch" — the API bullets below wait on
the client's copy of the matching UI view; the per-answer share already
comes from the UI. The client runs the attended read, the agent names
the view, period and pages, and every figure carries its window.)

- **Own-brand presence and position**, per cohort: `ai_tracker
  view=prompts`, deduped, split by the `type:` tag and by the first tag
  (category). `brand_found` gives presence; `avg_pos` separates "found"
  from "prominent" — present but mid-pack on the highest-value broad
  prompts is not leading them.
- **`brand_found` is a per-question presence flag and must not be presented
  as visibility.** It is `true` if the tracked brand was named in **any single
  answer** to that prompt within a window the API does not expose — one
  mention in a hundred answers sets it. `view=prompts` returns `brand_found` and
  `avg_pos` and **no execution counts**, so a per-answer share cannot be
  derived from the API at all. A `brand_found` tally is an at-least-once
  count; label it that way or leave it out. Core §13.5 holds the rule and the
  size of the distortion.
- **A promote or drop decision keyed on `brand_found` reads its series, not
  its current value** (core §13.6). The flag is not persistent: at last
  verification it flipped true → false between two weekly reads of the same
  prompt string. Record it per prompt per run, keyed on the deduped prompt
  string, and act only when at least the last two readings agree.
- **Visibility for a stakeholder deliverable = the share of answers naming
  the brand, with executions as the denominator, over a stated period — and
  that data is UI-only.** Route, in the tracker's prompts area:
  **prompts → by tags → period selector** (1d / 7d / 14d / 30d / 90d; on a
  young project the longer periods stay disabled until enough data has
  been collected). In
  that view, **"Visibility score" is the share of executions naming the
  brand** and **"Executions" is the denominator**; the **nested prompt rows
  under each tag carry the same two figures per prompt**, which is the level
  the deliverable needs. Extraction notes, each of which has silently
  corrupted a pull:
  - **The period is in the URL path**, not only the selector —
    `…/prompts-tags/tags/tags/lang/all/period/30d`. Read it off the URL and
    put it in the caption; never report a share without the window that
    produced it, and never assume the window a colleague's screenshot used.
  - **Expand the tags and read the nested per-prompt rows.** The tag-level
    row is an aggregate; the prompt-level rows under it are what a
    per-prompt or per-cohort table has to be built from.
  - **After a tag rename the history splits.** The old tag survives as an
    **unnamed ghost row** carrying its accumulated executions while the
    renamed tag starts fresh (§9.4), so a window spanning the rename is
    split across two rows. **Sum mentions and executions per prompt across
    both rows** to restore the full window — summing the *percentages* is
    wrong, because the two rows have different denominators.
  - **Check for a second page of the tags table.** It paginates and says
    "of N pages"; a set read off page 1 alone silently drops whole cohorts,
    and the resulting figure looks entirely plausible.
  - **The by-prompts view is the second route to the same two figures.**
    **prompts → by prompts**
    (`…/prompts-grouped/tags/tags/lang/all/period/<p>`) lists every prompt
    as its own row with Visibility score and Executions for the period in
    the URL, plus the country flag and language — so one pull serves both
    the per-prompt table and the §12 market check. It has no tag nesting to
    expand, but it paginates through hidden `span.page-lnk-N` anchors that
    appear only near the current page and is read by clicking them, never
    by fetching its URL (§12, Verification), and it lists
    only prompts with runs in the period, so a prompt missing from it is
    either unrun or wrongly filtered, not absent from the tracker.
  Sanity-check the result: executions per prompt should equal engines × runs
  in the window (e.g. four engines × six runs = 24). A prompt whose execution
  count is far off that product was added mid-window or did not run — handle
  it explicitly rather than letting it distort the denominator (core §13.4).
- **An event-impact claim reads a time series, never the period
  comparison.** The prompt table's "vs last time period" delta compares
  its window with the one before; on a young project the widest enabled
  comparison is the last month against the month before (observed on one
  project at last verification: the three-month window and the 60/90/180
  day comparisons stayed disabled). Before using any period comparison,
  check that the "before" window ends before the event. When the preset
  windows straddle it, read the prompt's weekly history (below) and mark
  the event date on it. The failure shape: both windows fall mostly after
  a listing went live, and their difference is presented as its impact.
- **Per-prompt time series: the prompt history module.** The prompt
  detail panel loads its history from a module whose path has the shape
  `…/prompt/<engine prompt id>/lang/all/page/<n>/_action/_project_prompt_history/…`.
  Fetched same-origin from the logged-in tracker page, it returns every
  run for one engine, 25 rows per page, each with the date, the brand
  position and the full answer with its source links (observed on one
  project at last verification). It is the route for any per-prompt
  series of mentions, positions, or citations of a given domain or URL;
  the API and the prompt table serve aggregates only.
  - **Read the four engine ids from the panel's engine tabs; never derive
    them.** Each prompt has one id per engine, and the prompt row's link
    carries one engine's id only. Guessing the others as consecutive
    numbers failed for a large share of prompts: ids skip, step by two or
    interleave. A tab's request can complete after the next prompt's panel
    opens and land in that prompt's capture, so wait several seconds after
    the last tab click before moving on, or attribute late requests by
    click order. Then confirm each id from its own response: the run rows'
    detail cell names the engine. An id that still returns no rows after
    the retries below is replaced by the id on that engine's tab, never
    dropped: a skipped engine silently shrinks that prompt's denominator.
  - **Read cited sources from the row's `redirect?u=` links, never its
    host links.** The `/host/` links in an answer row cover only some of
    the cited hosts; the redirect links carry the full cited URL for every
    source (observed on one tracker at last verification). Before building
    a table on the parse, reconcile the parsed count for one own host
    against that host's row in `ai_tracker view=sources_hosts` for the
    same window; a count far below the API's means the parse reads the
    wrong links.
  - **An empty or row-less 200 is a miss, never "no runs".** Read in bulk,
    the module answered HTTP 200 with an empty body, or a body with no
    parsed rows, for most ids on a first pass (observed on one project at
    last verification). Count such a response as failed and retry with backoff;
    only a response with rows is data.
  - **Page with `/page/<n>` only as far as the window needs.** Page 1
    holds the 25 newest runs, so a window of 25 runs or fewer needs no
    further page; past that, page until the window is covered or a page
    with rows returns fewer than 25.
  - **Positive control before trusting a series:** reconcile one prompt's
    named answers over the last 30 days with the by-prompts row for the
    same window. A mismatch means a page or an engine is missing.
  - **Read the module, not the panel chart.** The chart is an SVG whose
    points mark named days, not runs.
- **The Changes panel is a whole-project summary.** The prompts view's
  Changes panel compares four recent weeks with the four before: brand
  share per engine, prompts named per week, and won and lost answers with
  a probable cause. A domain filter in the URL and a ticked tag filter
  showed their chips and left its totals and the prompt count unchanged
  (observed on one project at last verification), so its headline figure
  includes the branded prompts. Quote it only as a whole-project figure.
  Take a segment's before/after (unbranded prompts, prompts citing one
  source) from that segment's per-prompt rows in the by-prompts list or
  from the history module. A filter chip on screen is not proof: confirm
  that a total moved before reading a filtered figure. Check the panel's
  stated causes against the answers before repeating them.
- **The UI reads stay out of scheduled runs.** The SISTRIX UI login
  lapses within days while the MCP's OAuth keeps working (observed on one
  account at last verification), so an unattended run looks healthy until
  its first UI call lands on a login page, and can then deliver only
  `brand_found` tallies. As long as the API serves no execution counts
  (recheck at each verification), a scheduled run takes only the API
  reads in this section and reports no visibility figure. The per-answer
  share, executions, the §12 flag-and-language check and any answer-text
  reading go to an attended session, booked for a time the user is
  working so a lapsed login can be restored on the spot. Open that session
  with one navigation to the tracker URL as a login probe before any
  read.
- **Competitor share of voice**: `ai_tracker view=competitors` is the only
  competitor figure the API exposes for tracker prompts, and it aggregates
  across all prompts including branded ones. Report it as "all-prompts
  aggregate, structurally favours the tracked brand"; do not present it as
  a discovery-only ranking. Per-prompt, per-competitor answer text is not
  retrievable for tracker prompts through the API (`ai_prompt_answers`
  serves the global pool only) — qualitative chat reading happens in the
  UI.
- **Sources**: `ai_tracker view=sources_domains` / `sources_urls` for the
  citation map behind "best / top [X]" prompts. These answers are usually
  grounded in a small set of third-party directories, listicles and
  rankings rather than candidates' own sites; where that holds, the
  highest-leverage action is standing within those intermediaries (core
  §11, pattern library; `sistrix-mcp` "Why doesn't our directory rank
  convert" recipe).
  In the UI Sources view, a row's prompt count may count answers (prompt
  × engine) rather than distinct prompts: a run-level read of the history
  module matched one day's "prompts" figure to the answers, which came
  from fewer distinct prompts (one reading on one project, not confirmed
  with SISTRIX). Say "answers", or reconcile against the module, before
  quoting it as a prompt count.
- **Which prompts cite a given URL or domain is a UI read, and a lower
  bound.** The API's sources views aggregate over the whole prompt set, so
  they cannot answer "which prompts cite URL X". In **Sources (URLs)**, a
  row's prompt-count cell links to the prompts view filtered on that URL —
  `…/prompts?filters=[["url","=","<url>"]]` — and
  `[["domain","=","<domain>"]]` typed into the URL filters on a domain the
  same way. The filtered view states no window, can miss a prompt whose
  answer cites the URL, and its per-URL count can differ from the API's
  `prompt_count` for the same URL (observed on one tracker at last
  verification). Report the list as "at least these prompts", and before
  citing a specific prompt–source pair, open the prompt's detail panel and
  find the URL in that answer's Sources list. Like every UI read here, it
  runs in an attended session.
- **Per-engine variance**: the `models` field on each prompt row says
  which engines the prompt ran on; a large gap between engines on the
  same prompt is the trigger for engine-level reading (core §13
  principles).
- **Empty vs not mentioned**: a prompt with no result on an engine is a
  different state from `brand_found=false`; keep the two apart in the
  denominator (core §11.22–11.23).

---

## §15 — SISTRIX implementation: gate items

Add to the core's gates:

- **Pre-authoring (§15.1):** every language–country pair in the approved
  market scope checked against **both** SISTRIX lists (§9.2) and recorded
  as import-capable, manual-panel-only (with the extra cost accepted by the
  user) or impossible (with the fallback decided) — where an import-capable
  pair other than the language's default country carries a post-first-run
  flag check in the plan (§9.2). Run this before a single
  prompt is written — it is the one gate whose failure cannot be fixed
  after the fact, only re-authored.
- **Pre-Write (§15.1):** budget derived from the quota formula with the
  chosen engines and frequency, sized on the recurring headroom from the
  crawl-history run rate rather than on remaining, and the tooltip values
  recorded with a date; upload settings per market recorded; every CSV passes the §15.4
  merged-set gates plus: first tag is a category on every row, exactly one
  `type:` tag per row, no semicolon in any prompt, **no ampersand in any
  tag name** (§9.4 — unfilterable in the UI, and expensive to rename
  later), UTF-8 clean, one file per language–country pair, tag spellings
  identical across files.
- **Post-upload (§12.5):** every newly uploaded prompt's country flag and
  language read in the UI by-prompts view and reconciled against the
  recorded upload settings, after the first run (§12, Verification); any
  prompt on the wrong market re-entered through the manual panel, not
  re-imported (§12, "Changing a prompt's market"). The API re-read alone
  does not pass this gate — it cannot see either field.
- **Pre-Analyse (§15.2):** at least one complete run at the tracker's
  frequency has finished; the post-upload flag-and-language check above
  is recorded as passed; `ai_tracker view=prompts` deduped before any
  count; the aggregate competitor view's caveat attached to any figure
  taken from it; **no `brand_found` tally reported as visibility** — where a
  visibility figure is needed, the per-answer share is pulled from the UI
  by-tags view with the period recorded (§13), the tags table checked for a
  second page, and any renamed tag's ghost row summed in; that pull, and
  the first Analyse as a whole, run in an attended session, never a
  scheduled one (§13).
- **Pre-Phase-B (§15.3):** no tracker hash, upload filename or quota
  figure on a stakeholder slide; competitor rankings from the aggregate
  view either excluded or explicitly labelled as all-prompts; **every
  visibility figure expressed as "named in x of N answers" with the answer
  count and the window in the caption** (core §13.5 and the §14 never-list),
  and any per-question at-least-once figure either dropped or labelled as
  such beside the per-answer share; every before/after-an-event figure
  read from a series whose "before" window ends before the event (§13).
- **Frequency decisions (§15.2):** no daily-vs-weekly recommendation
  supported by a comparison between markets running at different
  frequencies — the subsample test (§9.1) is the only read that answers it.
  Where the tracker is already running mixed frequencies, the run count per
  market is recorded with the findings and changes to low-run markets are
  limited to breakage (core §12.7).
