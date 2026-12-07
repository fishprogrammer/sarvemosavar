# GSC console buckets — 2026-12-07

Live probe + Search Console review after edge/CRM work.

## Page with redirect / typo slug

- `/shop/products/leble-paper` is **not** a noindex problem.
- Live probe: **301 → `/shop/products/paper-label`** (CRM/edge).
- Canonical target `paper-label` is indexable and titled correctly (لیبل کاغذی).
- Remaining risk: next.config/proxy local fixes still need **front deploy** for single-hop consistency on alternate paths.

## Duplicate without user-selected canonical

Soft-404 blog URLs still return **200 + indexable** HTML (no notFound / noindex / redirect on live):

- `/blog/uv-dtf` (probe confirmed soft-404)
- `/blog/fid-center`
- `/blog/uvdtf-machine`
- `/blog/labl`

**Fix path:** Studio CRM redirects exist for some; Next `[slug]` → `notFound()` + noindex is local-only until front deploy. Do **not** Validate Fix on Duplicate until deploy is live.

## Crawled — currently not indexed (CNI)

Large historical bucket remains: facet/filter URLs, feed leftovers, stale lbl-dtf style paths.

- Facet → `/shop` and feed → `/` redirects are live where wired.
- Validate remains Pending for older URL sets.
- Real PDPs need internal links / richer content so Google prefers them over thin variants.

## Discovered — currently not indexed

Low-value or thin URLs waiting in discovery. Prioritize linking money pages; ignore junk facets once redirected.

## Competitive note (irankohan)

Broad hub pages for «لیبل پشت چسب» / paper-label intent outrank thin single PDP.

- Enrich `paper-label` (FAQ, specs table, gallery).
- Consider a dedicated hub page rather than relying on one PDP for head terms.

## Audit snapshot

| Area | Score |
|------|------:|
| Overall | 61 |
| Technical | 54 |
| Content | 70 |
| Page | 49 |
| Schema | 60 |
| Local | 72 |

**Blocker for score jump:** front deploy (soft-404 blogs → 404/redirect + remaining proxy overrides).
