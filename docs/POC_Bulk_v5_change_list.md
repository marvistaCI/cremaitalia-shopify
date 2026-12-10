# POC_Bulk_v5 change list

**Status: deployed 2026-12-10** to "Crema Italia POC_Bulk_v5 Preview" (`186304430249`), proved by
pull-and-diff (40 files both sides, zero mismatches after normalising line endings, exactly one
theme of that name). This banner is narrative; CLAUDE.md §10 is the state of record.

## What changed

Home page copy, in Steve's words, reviewed together over three drafts before building.

### 1. Founder story ("An inspiration.")

- "you know what I mean" -> "you get it"; "the coffee in the cup seems extraordinarily delicious"
  -> "the coffee is extraordinary".
- The "Italian espresso in my cupboard" contrast is gone (Steve: it sounds dated and artificial).
  Replaced by "This was the taste and texture I remembered from Italy, and nothing I was buying in
  the US came close."
- New closer turns to the reader: "...to give you the same opportunity to discover and taste these
  roasts." An earlier draft closed on the roasters and the US market; Steve agreed it should
  return to the visitor.
- Kept "Once, as I was leaving Tuscany" (the draft's "when leaving Tuscany, a friend gifted me"
  dangles: the friend was not leaving).
- "these roasts", not "amazing" or "exquisite" (Steve left it to Code): plain register, nothing
  that reads as e-commerce loud.

### 2. Our model ("Curated, never aggregated.")

- The selection paragraph is now two: what curation means and who the roasters are ("typically
  small, family-owned operations, often run for generations"; "You won't find them in your grocery
  store aisle"), then how they are found (referral or serendipity, buy and taste a range, then ask),
  closing "They roast, we curate."
- Gone, knowingly: the Standard's approved "We choose a small number of roasters..." sentence and
  the "Si, we do this together" story.
- Bulk line only: the partners paragraph reduces to the Florida repack sentence (roaster's name,
  the coffee, the roast date on every bag). `main` keeps its own sealed-model paragraph.
- "Meet the full group on our Roasters page" -> "Discover our roasters." (same link).
- "caffe" (Italian) on both sections; no English "cafe" remains on the home page.

## Where it landed

Model-neutral copy on `main` (`08da55d`), merged forward to `poc-bulk` (`13e806f`, one conflict in
Our model resolved by keeping the new paragraphs plus the bulk-only Florida sentence).

## Verified

- Rendered text read back on the dev server: all seven paragraphs as approved; zero en/em dashes,
  zero exclamation marks, zero "cafe" on the home page.
- "Discover our roasters." opens the Roasters page.
- Looked at both sections at desktop width.
- `theme check` 9 offenses / 0 errors / 0 new.

## Open

- None. POC_Bulk_v2 (`185996279977`) was pruned 2026-12-10 on Steve's explicit go, after v5 was
  proven; name, id and role asserted against live JSON in the same run as the delete. Its batch
  is `1433509` on `main` and is redeployable. The line holds v3, v4, v5.
