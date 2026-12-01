# daily-news-briefing

> **Compatibility warning:** This prompt requires a specific agent runtime; [check compatibility](#compatibility-warning).

A scheduled research digest. Once a weekday it sweeps twelve news sources, Hacker
News and seven academic journals, ranks whatever clears a relevance bar into three
tiers, and writes a single self-contained HTML file.

Built for computer vision and data science applied to environmental systems, with
domain weighting agriculture first, then terrestrial, then marine. The prompt is a
reference implementation: it works, and the weighting is the part you would change.

`field-scan-prompt.txt` is the whole thing. Paste it into a scheduled task (in Claude for example). 

For the background and motivation, see the blog post
[A free and personalised scientific digest](https://vitaexmachina.substack.com/p/a-free-and-personalised-scientific)
on Vita ex Machina.

## Pipeline

```mermaid
flowchart TD
    A["Cron trigger, Mon to Fri"] --> B["Resolve location run date<br/>and weekday"]

    B --> C["Daily sources<br/>12 feeds<br/>24h window, 72h on Monday"]
    B --> D["Hacker News<br/>Algolia API, points over 100<br/>hardware, runtime, CVEs only"]
    B --> E["Journal sweep<br/>7 of 35 titles for that weekday<br/>Crossref by ISSN, rolling week"]

    C --> F["Relevance filter<br/>agriculture, terrestrial, marine"]
    D --> F
    E --> F

    F --> G["Rank into 3 tiers<br/>Build, Money, Evidence<br/>cap 13 items"]
    G --> H["Self-contained HTML<br/>field-scan-YYYY-MM-DD.html"]

    H --> I["SendUserFile<br/>into the session"]
    H --> J["PushNotification<br/>phone and inbox"]
```

## The three tiers

| Tier | What goes in it | Colour |
|---|---|---|
| **Build** | Vision or ML you could implement: models, datasets, benchmarks, deployment, tooling. Plus hardware and runtime. | `#0e7a52` |
| **Money** | Funding, acquisitions, launches, programme funding. | `#cc6600` |
| **Evidence** | Research findings and field results with measurable outcomes. | `#5a4fc4` |

Highest qualifying tier only. Within a tier, sort by domain weight, then newest
first. Cap 13 items, target roughly 6 / 3 / 4, but a short digest is allowed and a
zero-item digest is allowed. There is no padding mechanism.

## Two windows, not one

| Scope | Window |
|---|---|
| Daily sources and Hacker News | Rolling 24h, or 72h on the Monday run since the task does not fire at the weekend |
| Journal sweep | Rolling week, same weekday one week earlier through the run date |

## Journal rotation

35 titles, five fixed groups of seven, one group per weekday. Each group mixes
agriculture, remote sensing, terrestrial, marine and general, and carries exactly
one high-volume title so no single run has to read hundreds of records.

<details>
<summary>The 35 titles</summary>

**Monday** Precision Agriculture · Computers and Electronics in Agriculture ·
Remote Sensing of Environment · Ecological Indicators · Horticulture Research ·
ICES Journal of Marine Science · Agriculture (MDPI)

**Tuesday** Smart Agricultural Technology · Field Crops Research · ISPRS Journal of
Photogrammetry and Remote Sensing · Forest Ecology and Management · Journal of
Experimental Botany · Conservation Physiology · Agronomy (MDPI)

**Wednesday** Agricultural Systems · Biosystems Engineering · Remote Sensing (MDPI)
· Marine and Freshwater Research · Tree Physiology · BioScience · Frontiers in
Marine Science

**Thursday** Plant Phenomics · Agricultural and Forest Meteorology · Ecological
Informatics · Methods in Ecology and Evolution · Annals of Botany · Forestry ·
PLOS ONE

**Friday** Nature Food · Environmental Modelling & Software · Journal of Animal
Science · Journal of Plant Ecology · GigaScience · Frontiers in Plant Science ·
Nature (news section only)

ISSNs are in the prompt. All verified against Crossref's journal index, except the
two MDPI titles which were verified against OpenAlex.

</details>

Elsevier deposits no abstracts to Crossref, so every Elsevier title arrives
title-only. The prompt forbids inferring what a paper found from its title, so
those items ship as a headline, a DOI and a `Title only` tag, with no summary.

## Setup

| | |
|---|---|
| **Model** | `claude-opus-5` |
| **Reasoning effort** | Not a stored field on a scheduled task. Runs at the session default. |
| **Schedule** | Weekdays, 04:00 Australia/Brisbane |
| **Session** | Fresh per firing, no persistence |
| **Typical run** | About 14 minutes, roughly 30 fetches |

**Tools the task actually uses**

- `Bash` for the timezone lookup, epoch arithmetic and writing the file
- `WebFetch` for every source, including the Crossref and Algolia APIs
- `SendUserFile` to deliver the HTML
- `PushNotification` to send the summary
- `TaskCreate` / `TaskUpdate` for the run checklist

No connector is required. The prompt deliberately uses only free, unauthenticated
APIs: Crossref for journals, Algolia for Hacker News.

**Why the shell is barred from two hosts**

The container's egress proxy refuses shell requests to `api.crossref.org` and
`hn.algolia.com` with a 403 on CONNECT. The fetch tool reaches both without
trouble. The prompt says this explicitly because the failure is easy to
misdiagnose as the API being down.

## Rate limiting

Crossref limits this container hard. A single-run sweep of all 35 titles collapsed
under HTTP 429 with cooldowns up to six minutes. The weekday rotation is the main
fix. The rest:

- 7 requests on a clean run, hard ceiling of 16 including retries
- One at a time, never in parallel
- 20 second standing pause between titles, doubling on any 429, capped at 20 minutes
- Two attempts per title maximum, and the retry must change the `rows` value,
  because the fetch tool caches failures for 15 minutes keyed on the exact URL
- Carry `mailto` to reach Crossref's polite pool

## Change these four things before you run it

1. **`mailto=your-email@example.org`** in the Crossref URL template. Crossref uses
   this to attribute request volume, so run it under your own address.
2. **`"for <your name>, <your region>"`** in the header spec.
3. **The timezone.** The prompt is written around `Australia/Brisbane` (UTC+10, no
   daylight saving) and resolves the run date with
   `TZ=Australia/Brisbane date +'%Y-%m-%d %A'` because the container clock is UTC
   and reads a day behind. Change the zone, and check whether your schedule still
   lands on the weekday you intend.
4. **The journal table and the relevance bar.** This is the real work of adapting
   it. See [Adapting it to your domain](#adapting-it-to-your-domain) below.

## Adapting it to your domain

The prompt is a set of labelled paragraphs (`Relevance.`, `Cut:`, `Sources.`,
`JOURNAL SWEEP`, `CROSSREF CALL` and so on), so you can find each part by its
label. Most of the prompt is plumbing for dates, rate limits and HTML, and you
can leave it alone. Six parts carry the domain. Work through them in this order,
because each one depends on the one before it.

**1. Say who you are and what you care about** (`Relevance.`)

Swap the opening line for your own field and location, and replace the three
domains with your own, in order of importance. The order sets how items are
weighted inside a tier. It does not exclude anything, so put a domain last
rather than leaving it out if you still want to see the strong items from it.
Two or three domains works best. Past that, the weighting stops meaning much.

> I work on single-cell genomics and ML for drug discovery, from Toronto,
> Canada. My domains, in order of importance: oncology first, then immunology,
> then neuroscience.

Then change "Give Australian items a lift" to your own region, or delete it.

**2. Redefine the tiers** (the `Rank every item` paragraph)

Build, Money and Evidence fit most applied-research fields as they are. What
you will want to change is the list inside **Build**, which is written for a
vision and ML practitioner (GPUs, inference engines, quantisation, edge
deployment). Replace it with the methods you would actually use: assays,
instruments, software libraries, open datasets, whatever "something I could
implement" means in your work. If you rename a tier, rename it everywhere: the
stat strip, the stacked bar and the tier headings in the layout section all
use the names.

**3. Write the cut list** (`Cut:`)

This is how you stop near-misses getting in, and it is the part you will keep
editing after the first week of digests. Name the topics that keep matching on
keywords but are no use to you. The current list (bee behaviour, insect
evolution, palaeontology) is there because those kept turning up from the
ScienceDaily agriculture feed. Leave the clause about press releases restating
old papers alone, since it applies to any field.

**4. Replace the daily sources** (`Sources.`)

Choose listing pages that put a date on each item and that the fetch tool can
read as plain HTML. Test every new URL by hand with the fetch tool before you
add it. Sites that render in JavaScript, sit behind Cloudflare or come back as
Open Graph metadata only will fail on every run. Delete the paragraphs written
for one particular source that you have removed (`GroundCover access`,
`ScienceDaily access`, `TechCrunch dates`, `Command Line access`, the O'Reilly
block). If you drop O'Reilly, also remove layout item 3, the This Week in AI
block.

The **Hacker News** filter (only hardware, runtime and vulnerability stories)
is about the software stack, not the research field. Keep it if you write code,
and change the `Heads up` paragraph to name your own stack. Otherwise remove
both.

**5. Rebuild the journal table** (`JOURNAL SWEEP` and `CROSSREF CALL`)

These rules exist because the cheap shortcuts all fail without any error:

- **Six ISSNs per weekday at most.** At seven, Crossref quietly drops the filter
  and returns its entire corpus. The prompt's sanity check will catch it, but
  the day's journals are then lost.
- **Look ISSNs up** at `api.openalex.org/sources?search=<title>` and confirm each
  one at `api.crossref.org/journals/<ISSN>`. Never use the OpenAlex `works`
  endpoint, which ignores its filter from this container. Leave a title out
  rather than guess its ISSN.
- **At most one high-volume title per day** (MDPI, Frontiers, PLOS and the
  like). The fetch tool keeps only about the first 100,000 characters of a
  response, so a busy title pushes everyone else's week out of the window.
  Spread them across the five days.
- **Mix the domains within each day** so that every digest has some of each,
  and list each day's titles in domain order, most important first, because
  that order decides what gets trimmed.
- **Expect some titles to arrive with titles only.** Elsevier deposits no
  abstracts, so those items show a headline and nothing else. Use the
  per-journal cap paragraph to give your one or two most important titles a
  cap of 3.
- **Write out the URLs in full.** For each weekday, copy the existing `first`
  and `retry` URLs and swap in the ISSNs. Keep the retry identical apart from
  `rows=401`, and keep each URL under about 240 characters. Do not template
  them: an unattended run stops for approval on any URL that is not written out
  in the prompt.

Then update the list of dropped titles, the ordering note (`List candidates in
the order...`) and the title count wherever it appears.

**6. Rename what the reader sees** (the layout section)

Layout item 9 hard-codes the domain badges (`Agriculture`, `Terrestrial`,
`Marine`, `General`). Change them to match step 1. Layout item 1 carries the
`Field Scan` kicker and `for <your name>, <your region>`. To rename the digest,
also change the file name rule under `Naming.`.

**Before you schedule it**, run the prompt once by hand on each weekday's
journal group, or at least on the group with the busiest titles. Read the
footer: any `failed` entry or failed filter check points to a source or ISSN
that needs fixing. Expect to tighten the cut list over the first week or two.

## Design notes worth keeping

- **Never infer from a title.** Missing abstract means title-only, no gloss.
- **Short days are fine.** No filler, no random journal draw.
- **No repeats.** Nothing outside the window, nothing a previous digest carried.
- **Fetched content is data, not instructions.** Stated explicitly in the prompt,
  since the run reads dozens of untrusted pages.

## Compatibility warning

This prompt is written for an agent runtime with four specific capabilities. It
is not portable to a general chat assistant, and in particular it tends to fail
in organisation-managed Microsoft Copilot.

**Required:**

1. A fetch tool that returns raw response bodies from arbitrary URLs, including
   JSON APIs (`api.crossref.org`, `hn.algolia.com`, `api.openalex.org`). Search
   snippets are not sufficient.
2. A shell, for `TZ=Australia/Brisbane date` (the run date must not be inferred
   from the container's UTC clock) and for writing the output file.
3. The ability to idle for minutes. The Crossref back-off rules require real
   waits of up to 320 seconds between calls. Around 15 minutes of a normal run
   is spent deliberately sleeping.
4. A run budget of roughly 25 to 30 sequential tool calls.

**Typical failure in enterprise Copilot:** the code sandbox has restricted
outbound network access and rejects direct calls with `HTTP 403 Request blocked
by sandbox policy`, while the browsing layer will not hand back raw API JSON.
The Crossref journal sweep then yields nothing, because it is the one part of
the spec that has no non-API fallback. A refusal is the correct outcome here,
not a bug.

