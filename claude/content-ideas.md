# Content ideas — blog and sub-service pages

Backlog of candidate pages for the monthly loop. Work through it one or two
items a month. **Do not mass-generate from this list**: the brief's §2 rule
against thin, near-duplicate content applies, and a half-built page ranks worse
than no page.

All volumes are UK monthly searches from DataForSEO
`keywords_data/google_ads/search_volume/live`, `location_code: 2826`, pulled
**27 November 2026** for £0.09. "Comp" is the Google Ads competition index,
0 to 100. That index measures *paid* competition, so treat it as a rough proxy
for organic difficulty, not a measurement of it.

---

## Read this before picking anything off the list

**The informational terms are an order of magnitude bigger than the local
commercial ones, and far harder to win.** `loft conversion cost` is 4,400 a
month; `builder torquay` is 210. But the national SERPs for cost and
planning queries are held by Checkatrade, MyBuilder, HouseholdQuotes and
similar aggregators with domain authority this site will not approach. A
realistic return on a blog post here is long-tail capture, topical support for
the service page it links to, and something to send an enquirer. It is **not**
position one for a 4,400-volume national term, and the monthly report should
never imply otherwise.

**The local commercial terms are small but convert.** Someone searching
`builder torquay` is ready to call. Someone searching `how much does a loft
conversion cost` is six months out and may be in Carlisle.

**The local pack sits above the organic results for most `<trade> <town>`
queries.** §5.3 of the kickoff audit found `local_pack` and `google_reviews`
features on these SERPs. A Google Business Profile workstream would likely move
more enquiries than any town page, and none is scoped for this site. Worth
settling that before building ten town pages.

**Terms that returned no data at all**, so nothing should be built for them:
`carpenter bishopsteignton`, `builder bishopsteignton`, `carpenter torbay`,
`loft conversion torbay`, `loft conversion teignmouth`, `house extension
exeter`, `house extension torquay`, `decking installer devon`, `wood flooring
fitter devon`, `window fitter devon`, `door fitter devon`. Note especially that
`house extension <town>` has no measurable demand while `builder <town>` has
plenty: the pattern is trade plus town, not service plus town.

---

## Blog ideas

**There is no `/blog` route on this site.** Every item below needs that route,
`BlogPosting` schema and an index page built first. That is a development task,
not a content task, and it should be its own issue before any of these are
written.

### Tier 1 — low competition, real volume, directly supports a service page

| # | Working title | Term | Vol | Comp | Links to |
|---|---|---|---|---|---|
| 1 | Do I need planning permission for a loft conversion? | `do i need planning permission for a loft conversion` | 1,000 | **18** | `/services/loft-conversions` |
| 2 | How long does a loft conversion actually take? | `how long does a loft conversion take` | 590 | **14** | `/services/loft-conversions` |
| 3 | Building regulations for a loft conversion, in plain English | `building regulations loft conversion` | 590 | 39 | `/services/loft-conversions` |
| 4 | Do I need planning permission for an extension? | `do i need planning permission for an extension` | 480 | **21** | `/services/extensions` |

These four are the best of the list. Competition indices of 14 to 21 against
volumes in the hundreds is unusual, and all four are questions Paul answers on
the phone every week, so the copy can be genuinely first-hand rather than
rewritten from other sites. Start here.

### Tier 2 — high volume, hard, but strong topical anchors

| # | Working title | Term | Vol | Comp | Links to |
|---|---|---|---|---|---|
| 5 | What does a loft conversion cost in 2027? | `loft conversion cost` / `how much does a loft conversion cost` | 4,400 / 2,400 | 62 / 51 | `/services/loft-conversions` |
| 6 | What does a single storey extension cost? | `house extension cost` | 1,900 | 78 | `/services/extensions` |
| 7 | What does a new kitchen cost, fitted? | `how much does a new kitchen cost uk` | 480 | 71 | `/services/kitchens` |

Cost posts are the most-read content in this trade and the hardest to rank.
**Only write these with real numbers Paul will stand behind.** A cost article
with invented or hedged figures breaches §4 of the brief and is worse than
nothing: it generates enquiries at prices the business cannot honour. If Paul
will not commit to ranges, skip the tier entirely.

### Tier 3 — small volume, but cheap to win and useful to link from

| # | Working title | Term | Vol | Comp | Links to |
|---|---|---|---|---|---|
| 8 | Cut roof or trusses? | `cut roof vs trusses` | 10 | **0** | `/services/cut-roofs` |
| 9 | Engineered or solid wood flooring? | `engineered wood vs solid wood flooring` | 170 | 82 | `/services/flooring-decking` |
| 10 | Choosing decking timber for a Devon coastal garden | `best wood for decking uk` | 20 | 100 | `/services/flooring-decking` |
| 11 | Party wall agreements, and when you need one | `party wall agreement extension` | 20 | 36 | `/services/extensions` |

Number 8 is tiny but at competition index **0**, and cut roofs are a genuine
specialism almost nobody writes about. Number 10's volume is for the national
term; the value is the coastal angle, which is a real differentiator in Torbay
and not something a national site can write credibly.

---

## Sub-service page ideas

The eight `/services/[slug]` pages are currently the deepest level. Anything
below is a new routing depth. **Each new page needs at least three inbound
internal links from distinct live pages before it counts as done** (§3), and
those links have to come from somewhere, so build slowly.

### Tier 1 — the standout

| # | Page | Term | Vol | Comp | Parent |
|---|---|---|---|---|---|
| 1 | **Dormer loft conversions** | `dormer loft conversion` | **4,400** | **31** | `/services/loft-conversions` |

This is the single best opportunity found anywhere in the audit or this pull:
4,400 searches a month at competition index 31. It is a real, specific thing
Paul builds, it is the most common loft conversion type, and it has an obvious
parent page. If only one page gets built from this document, build this one.

### Tier 2 — service variants with demand

| # | Page | Term | Vol | Comp | Parent |
|---|---|---|---|---|---|
| 2 | Single storey extensions | `single storey extension` | 1,900 | 99 | `/services/extensions` |
| 3 | Bespoke media walls | `bespoke media wall` / `media wall installer` | 720 / 590 | 100 / 100 | `/services/media-walls` |
| 4 | Garden rooms and outbuildings | `garden room devon` | 140 | 90 | new, or under extensions |
| 5 | Fitted wardrobes and storage | `fitted wardrobes devon` | 30 | 87 | new |

Competition index 99 to 100 on items 2 and 3 means the paid auction is
saturated. Organic may still be winnable, but do not expect quick movement, and
check the live SERP before committing to either. Item 3 is awkward: the site
already has a media walls page, so a child page risks competing with its own
parent. The cannibalisation rule in §2 would apply, and the honest answer may be
to strengthen the existing page rather than add a child.

### Tier 3 — town pages (this is TAN-64)

The kickoff audit's largest finding: every page targets "South Devon", not one
targets a town, and demand is overwhelmingly town-specific.

| # | Page | Term | Vol | Comp |
|---|---|---|---|---|
| 6 | **Builder in Torquay** | `builder torquay` | 210 | **32** |
| 7 | Builder in Exeter | `builder exeter` | 590 | 43 |
| 8 | Carpenter in Exeter | `carpenter exeter` | 320 | 51 |
| 9 | Carpenter in Torquay | `carpenter torquay` | 140 | 44 |
| 10 | Builder in Newton Abbot | `builder newton abbot` | 110 | 56 |
| 11 | Builder in Paignton | `builder paignton` | 90 | 46 |
| 12 | Carpenter in Newton Abbot | `carpenter newton abbot` | 70 | 45 |
| 13 | Carpenter in Paignton | `carpenter paignton` | 50 | 53 |

**Torquay or Exeter first is a genuine choice, not an obvious one.** Exeter has
the better raw numbers: 590 searches against Torquay's 210, and a better
volume-to-competition ratio (13.7 against 6.6). Torquay has the lower
competition index of the two (32 against 43) and, more importantly, is core
service area, where Exeter is the edge of it.

Recommend Torquay first on proximity grounds, but that assumes Paul would
rather have Torquay work than Exeter work. If he is happy with the travel,
Exeter is the bigger prize. Ask him.

**Two warnings on this tier.** Town pages are the classic route to thin,
near-duplicate content, which the brief explicitly forbids and which Google
handles badly. Each page needs genuinely different copy: real local projects,
real streets and areas, specifics only someone who works there would know. If
there is not enough distinct material for eight towns, build two good ones
rather than eight thin ones.

And see §5.3 again: the local pack sits above organic on most of these queries.
A page can rank perfectly and still sit below three GBP listings.

### Tier 4 — maintenance and handyman

| # | Page | Term | Vol | Comp | Parent |
|---|---|---|---|---|---|
| 14 | Handyman services in Torquay | `handyman torquay` | 90 | 43 | `/services/maintenance` |
| 15 | Property maintenance for landlords | `property maintenance devon` | 10 | 33 | `/services/maintenance` |

Item 14 is interesting: "handyman" is a different search intent from
"maintenance contracts", and the existing page targets the latter. Worth asking
Paul whether he wants handyman enquiries at all before building for them, since
the answer shapes whether this is an opportunity or a distraction.

---

## Suggested order

If the programme runs one blog post and one page a month:

1. Build the `/blog` route (development task, blocks every blog item)
2. Sub-service: **Dormer loft conversions** — best opportunity on the list
3. Blog: **Planning permission for a loft conversion** — lowest competition, highest intent fit
4. Sub-service: **Builder in Torquay** — best town opportunity
5. Blog: **How long does a loft conversion take** — competition index 14
6. Settle the GBP question before building more town pages

Everything above assumes Paul confirms he does the work in question. The §4
accuracy rule applies to a page's existence as much as its copy: do not build a
page for a service the business does not offer.
