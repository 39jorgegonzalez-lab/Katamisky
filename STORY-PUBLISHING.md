# Publishing Henry’s story

**This repository is public. Never put sensitive or unapproved memoir drafts here.**
Write and edit privately outside this repository. Never commit pseudonym keys, private
identity maps, addresses, confidential correspondence, legal notes, private allegations,
credentials, or unpublished evidence. GitHub Pages exclusions are not confidentiality:
committed source remains visible on GitHub, even when its status is `draft`.

## The author’s seven decisions

1. Write privately.
2. Edit and approve the actual text.
3. Choose the approved title and meaningful permanent slug.
4. Choose optional approved artwork or archival material.
5. Add only approved publication material to KATAMI SKY source.
6. Build and preview; review mobile, wording, captions and navigation.
7. Explicitly approve publication, publish, and verify the live page.

See [AUTHOR-PUBLISHING-QUICKSTART.md](AUTHOR-PUBLISHING-QUICKSTART.md) for the short checklist.
Three installments are published. Starter files and test fixtures are not memoir content.

## Create the source safely

Run `python3 scripts/new_installment.py`. It asks for chapter ID, approved title,
permanent slug, short description, intended date and source filename. It creates a
copy of `templates/memoir-prose.html` and inserts its metadata without hand-editing JSON.
It refuses duplicate URLs, existing filenames, invalid paths and malformed metadata.
It always starts with `status: "draft"` and `authorApproved: false`; it never publishes.
The starter contains no invented autobiographical material. Replace its fields with
approved text, and remove every unused component. Do not use it to write sensitive drafts.

The approved chapter title belongs in `content/chapters.json`. Installment metadata
lives in `content/installments.json`; entries appear in reading order. The `id` is the
permanent slug: `/story/chapter-01/meaningful-slug/`. Legacy `pageNumber` metadata does not control the finalized book sequence.
Use `pageBreaks` as documented below; do not use page-number URLs.

Section order is defined by `chapters.json`, with installment order preserved within
each section. `prologue` is the unnumbered Prologue (`kind: "prologue"`, `number: ""`)
and contains only “I have been angry for as long as I can remember.”
`chapter-01` is Chapter 1 — Before Me, beginning with “Before there was me, there was
already a story.” Future chapters follow Chapter 1. Parts are not currently modeled.
The Prologue installment retains its previously published address through `permalink`;
this separates hierarchy from permanent URLs and preserves existing reading positions.
Never change a published permalink merely to match its section ID. Refresh the reader
module/manifest cache versions when changing published metadata.

For paragraph-only installments, optional `pageBreaks` lists the paragraph numbers
after which a book page ends (for example, `[18, 29, 46, 64]` creates five pages).
These are display boundaries only: the builder preserves every paragraph's text
and punctuation. Touch readers can swipe horizontally; numbered controls sit below
the current page. The permanent installment URL stays the same, with optional
`#page-2` fragments. Printing or disabling JavaScript exposes the complete text.

## Approval is separate from publication

| status | authorApproved | Production build | Local approved-draft preview |
|---|---|---|---|
| draft | false | Omitted | Omitted |
| draft | true | Omitted | Included after content validation |
| published | true | Included after all safeguards | Included |
| published | false | Build refused | Build refused |

Set `authorApproved: true` only after reviewing the actual source, title, description,
chapter title and any illustrations. **Keep status `draft` until the publishing decision.**
An approved draft may remain unpublished indefinitely. Its committed source is still public.

```sh
python3 scripts/build.py --preview-drafts
python3 -m http.server 8765 --bind 127.0.0.1 --directory .qa/draft-preview
```

Open `http://127.0.0.1:8765/`. This isolated preview includes approved drafts and is
labeled NOT PUBLISHED with noindex metadata. It does not change production pages,
metadata, published-path registry or production manifest. It permits intended future
dates for editorial review only. Never upload `.qa/draft-preview` or use it as deployment
output. Unapproved entries never appear. Stop the server before changing preview folders.

## Images and provenance

Use the figure components in `templates/memoir-prose.html`. Their consistent metadata
format uses a visible editorial label, an image with `alt`, and a caption/metadata block:

| Field | Location / rule |
|---|---|
| TYPE | `data-type` on figure: narrative, vignette, artifact or transcription |
| AUTHENTICITY | `data-authenticity` and visible label: reconstruction, authentic or transcription |
| SOURCE | Labeled Source text in `artifact-meta`, only when supplied |
| CAPTION | `literary-caption` or figure caption, author-approved text |
| ALT TEXT | Image `alt`, concise accurate description; empty only for decoration |
| DATE | Labeled date or `time` with a known ISO date; omit if unknown |
| CREDIT | Labeled Credit text, only when supplied |

Unknown provenance stays unknown. Do not invent a date or claim a family-archive source
without evidence. Distinguish “Illustrated reconstruction based on Henry’s recollection”
from an actual archival photograph/document. Label recreated documents as recreated.
Put approved compressed images under `assets/images/story/` or `assets/images/archive/`.
Set actual dimensions and lazy-load below the fold. Actual handwriting needs a readable
transcription. Set `document: true` for `.document-text`; this enables IBM Plex Mono.

Normal dialogue uses Source Serif 4, thoughts its italic, restrained emphasis its semibold,
environmental text Inter. Keep Playfair Display for literary headings. Use original mature
graphite/charcoal/ink qualities, not a named artist imitation. Illustrate the memory, not
the spectacle of injury. Never invent memoir events, documents or photographic evidence.

## Optional related objects and email

Empty `objects: []` renders nothing. Objects are editorial context first: archival objects,
museum/reference links, historical context, modern equivalents and relevant memorabilia
are all valid. Each needs `title`, HTTPS `url`, and an author-supplied `connection`.
Ordinary reference links are not marked sponsored. Set `affiliate: true` for commercial
affiliate links. Amazon URLs must contain `tag=katamisky-20`; these get sponsored/nofollow/
noopener and the Amazon disclosure automatically. Keep all objects after the memoir.

No public email form is rendered. `templates/email-update.html` is an inactive specimen.
Before enabling the latest-installment slot, connect a real provider, verify consent,
unsubscribe and delivery, and update the privacy notice. Never fake signup success.

## Publish and verify

After the explicit publishing decision, set `status: "published"`, leaving approval true.
Use a real publication date no later than today. Then run:

```sh
python3 scripts/verify.py
python3 -m http.server 8765 --bind 127.0.0.1 --directory .qa/public
```

The single command reuses the builder, static checker and publication/workflow tests.
Malformed JSON, missing fields/sources, duplicate URLs (including drafts), unapproved
publication, future dates, unfinished placeholders, unsafe markup, broken local links,
missing images, invalid HTML and disappearing published URLs stop the build. Generated
pages are validated before any production file is written; validation failures leave
existing output intact. This does not provide filesystem transaction recovery after an
operating-system/disk failure: keep the Git rollback point.

The builder automatically updates Previous/Next, Chapter Index, Archive, latest marker,
Begin the Story, sitemap and progress allowlist from published metadata. Do not hand-edit
these generated pages or `assets/js/story-manifest.js`. The shared layout is
`templates/story-installment.html`; prose stays ordinary HTML and works without JavaScript.
Continue Reading uses browser storage only and rejects unpublished/stale paths.

Review 320, 375, 390 and 430px, plus desktop: text size, margins, images, captions, navigation,
buttons, no sideways scrolling. Check keyboard focus and links. For implementation changes,
run the browser regression described in README. Review `git diff` and `git status`; ensure
no private material or `.qa` output is staged. Commit approved source and generated output
together. Fetch remote main, reconcile new work, and push without force.

Wait for GitHub Pages deployment success. Hard-refresh https://www.katamisky.com/ and
follow Begin/Continue, Previous/Next, Chapter Index, Archive and About. Check fonts, assets
and console. Verify `/templates/story-installment.html`, `/content/installments.json`,
`/tests/browser.cjs`, `/scripts/build.py`, `/docs/IMPLEMENTATION.md`, `/package.json`,
`/STORY-PUBLISHING.md`, `/AUTHOR-PUBLISHING-QUICKSTART.md` and `/README.md` return 404.
Jekyll exclusions must be checked on the real host, not inferred from a local export.
Ask the owner to repeat homepage/nav/fonts/margins/buttons/story/chapter/archive/no-sideways-
scroll checks on a real phone. Include all three published installments in reader checks.
Do not claim deployment or live verification when a push fails.

## Permanent URLs and rollback

Never rename/remove a published slug to satisfy a build. `content/published-paths.json`
protects previously published URLs. For an exceptional move, implement and test a retained
old-URL compatibility page/redirect before any registry migration; this requires a reviewed
code change, not deleting a registry entry. Old bookmarks must keep working.

Known original production rollback: `2e0a704846235f6724a1b4045a96303b185ac85f`.
Record current remote HEAD before every release. Revert through a normal reviewed commit;
never force-push over later work. Keep CNAME exactly `www.katamisky.com`.

## Permanent book structure and continuous pages

KATAMI SKY is organized as BOOK → CHAPTER → TITLED INSTALLMENT → CONTINUOUS
STORY PAGES. Prologue remains separate from the numbered chapters; Chapter 1 —
Before Me begins the chronological memoir. Installment titles are approved prose
metadata, not interchangeable with chapter titles. The existing chapter/title
presentation and subtle installment numbering remain in use.

`pageBreaks` defines editorial paragraph boundaries, not viewport-sized screens.
An installment has `len(pageBreaks) + 1` pages. Use an empty array for one finalized
page. Length is flexible; never pad, truncate, or split paragraphs to hit a quota.
Once a book uses finalized pages, the build rejects published installments with
missing page boundaries, rather than inventing a count. Legacy all-unpaginated
fixtures remain supported without assigning book-page numbers.

The builder traverses published installments in chapter/reading order, including
Prologue, and derives each page's `data-book-page` plus its installment's displayed
range. It starts at 1 and carries the counter across every installment and chapter.
No manually maintained offsets or page-number fields are needed. Appending an
installment automatically continues the sequence. Reordering earlier installments
or changing their finalized page boundaries renumbers later pages and needs
explicit editorial review; routine publication should append in reading order.

Canonical URLs and `#page-N` fragments retain their existing meanings: N is the
local page position within that installment, even when the visible book number
is different. Fragments are not indexable page documents. Saved reading fractions,
URLs, and story order remain unchanged, so existing Continue Reading positions
need no migration. Page controls turn within the installment; the existing
Previous/Next installment links cross installment boundaries.

## Page density (all future installments)

The canonical desktop format is the existing **680px text column at a 1440px viewport**, Source Serif 4 at 19.2px and 1.55 line height, default browser zoom. Target **28–31 rendered body-text lines per book page**, excluding paragraph gaps, headings and navigation. This is an editorial window, not an inflexible law: document a genuine pacing reason for exceptions (including 27 or 32). Mobile wrapping is not constrained to this range.

1. Keep approved paragraph markup/text intact. Choose `pageBreaks` only between whole paragraphs. Never create an underfilled final page merely to keep an old page count.
2. Run `python3 scripts/page_density.py --prepare`. Serve the resulting `.qa/public` preview and open `/density-review.html`. The private review measures actual browser layout with loaded local fonts, counts every published page, flags short wrap endings and locked 1–3-word paragraphs, checks widths 320/375/390/430/768, and proposes evenly distributed breaks using the same target automatically. Proposals are starting points: review narrative connections and keep dependent phrases, lists, and reveals together where practical.
3. Apply the chosen breaks in `content/installments.json`, rebuild the private review, and measure again. Do not publish the review HTML. It is generated only inside `.qa/public`, never the production source tree.
4. Download the final measurement JSON. Enter explanations in each installment's `exceptions` object using **local page numbers** as keys for out-of-window pages. Resolve accidental short wraps; a genuine unavoidable wrap needs `wrapException`. Locked short paragraphs require an editorial list, not silent correction.
5. Run `python3 scripts/page_density.py --record /absolute/path/to/page-density-measurements.json`. This validates the report against current manuscript hashes, typography/font signature, and page breaks, then records it in `content/page-density.json`. Run the normal `python3 scripts/verify.py`. Verification now fails if a published installment lacks current density evidence or an out-of-window page lacks its literary explanation. A new installment therefore inherits the same target and review gate automatically.
6. Test live page controls, installment Previous/Next, Continue Reading, and desktop/mobile presentation. Publish through the existing workflow only after these checks.

Balanced paragraph wrapping prevents accidental tiny end lines in supporting browsers. It changes no characters or paragraph boundaries. Other engines may wrap differently; paragraph-ending lines can naturally be shorter. Do not introduce nonbreaking text, shrink fonts, or alter memoir prose to force an exact count.

Page numbers still derive continuously from finalized `pageBreaks`. Existing URLs and local `#page-N` hashes retain their meaning as installment reading positions. New saved positions include their pagination boundaries; when boundaries change, restoration selects the new page containing the start of the previously saved page, favoring a little rereading over skipping text. `legacyPageBreaks` records the pre-density boundaries for older saves that lacked this metadata; keep that initial fallback unchanged.

## Reader-facing dates

Publication and saved-progress dates are internal only. Never display them in installment headers, homepage cards, Story, Chapter or Archive navigation. Headers show only the derived page range (for example, “Pages 11–15”). Keep technical publication dates for validation, ordering and structured data; do not alter dates that are part of approved memoir prose. The shared listing renderer and installment template apply this presentation rule automatically to future installments.
