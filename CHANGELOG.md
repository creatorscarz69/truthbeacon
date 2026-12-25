# Changelog

All notable changes to TruthBeacon are documented here.

## 2026-12-25

### Scannable verification card (▦ SCAN CARD)

- Every claim card in **CONSOLE** and **SWARM** has a new **▦ SCAN CARD** button (next to ▦ QR). It downloads a 1200×1200 PNG, `truthbeacon-scan-<first 12 hex of SHA-256>.png`, made on your device: the status badge, the claim text (wrapped, cut with … if very long), the **full SHA-256 fingerprint**, rounds, created and card-made times (America/New_York), source and independent-site counts, a **QR code of the claim's portable `#c=` check link**, and the footer "Free, local-first, no tracking: creatorscarz69.github.io/truthbeacon/". Unlike the 1200×630 ▣ CARD image, a posted or printed scan card can be scanned with a phone camera: the link opens TruthBeacon, fingerprint-checks the claim and offers to save it as UNRESOLVED.
- The QR code uses the existing built-in encoder and the same portable link as ▦ QR / ↗ SHARE, drawn with an integer module size and a 4-module white quiet zone. If the link is too long for one QR code (over 2,953 bytes), the card is still made, with a note in place of the QR pointing to 📄 PROOF or ❝ CITE.
- On touch devices that can share files, the card goes to the device share sheet with the portable link; elsewhere it downloads. DEMO claims ask for confirmation first. Review notes are never drawn. Canvas text is drawn, not parsed as HTML. Nothing is fetched or uploaded; works offline.
- No storage changes: `truthbeacon:v1:claims`, `truthbeacon:v1:follows` and other keys are unchanged and no keys are added. Making a scan card does not change a claim's broadcast count. Service worker cache bumped to `truthbeacon-v1-2026-12-25-scan-card`.
- Validation: inline JS and `sw.js` pass `node --check`; all 17 existing jsdom suites plus the new `scancard.dom.test.js` pass (18 total). Headless Chrome: cards for a short CERTAIN claim and a 1,900-character PROBABLE claim decoded (jsQR) to exactly the portable `#c=` link, with no notes in the payload, and the decoded short link opened with FINGERPRINT MATCH; a 2,000-character Unicode claim too large for QR showed the fallback note. Not checked: scanning a posted, compressed image with a real phone camera.

## 2026-12-24

### Copy the Link, Giscus comments and books by the author

- **🔗 Copy the Link** button in the header (visible on desktop and mobile). It copies the canonical site URL `https://creatorscarz69.github.io/truthbeacon/` plus the current path, without query parameters (such as `utm_*`) or the hash, so no tracking data is copied. It uses `navigator.clipboard.writeText`, falls back to a temporary textarea with `execCommand('copy')`, and finally to the existing manual-copy dialog. A short toast confirms the copy. Where `navigator.share` exists (mostly mobile), a **↗ Share** button appears next to it and shares the same clean URL. Existing per-claim `#c=` links and share features are unchanged.
- **Comments (Giscus / GitHub Discussions)**: a COMMENTS section below the ledger, backed by GitHub Discussions on `creatorscarz69/truthbeacon` (repo id `R_kgDOVvDKCQ`, category **Announcements**, id `DIC_kwDOVvDKCc4DOSS4`), mapped by pathname, dark theme, reactions on, input at top. The `https://giscus.app/client.js` script is injected only when the section scrolls into view (IntersectionObserver) or **💬 Show comments** is pressed, and never in the `?embed=1` / `#embed` or `?rss=1` / `#rss` views. If Giscus cannot load (for example while the Giscus GitHub app is not installed), the error frame is hidden and a short note links to the Discussions page instead. `sw.js` lets `giscus.app` requests pass straight to the network and never caches them. Comments are visitors' opinions, not verification of any claim.
- **Books by the author**: a small section under the comments with Richard Paul Shover II (writing as Boris Scarz Sanctuary Wolf), linking *A Scar Upon Creation... 33 degrees of Cipher* (Eternal Scars Saga) and *The Garden of Eve* (marked **Mature content (18+)**) on Gumroad, with `target="_blank" rel="noopener"`.
- No storage changes: `truthbeacon:v1:claims` and `truthbeacon:v1:follows` are unchanged and no keys are added. Service worker cache bumped to `truthbeacon-v1-2026-12-24-copy-link-comments`.
- Validation: inline JS and `sw.js` pass `node --check`; all 17 jsdom suites pass, including the new `copylink-comments.dom.test.js`. Headless Chrome confirmed lazy loading on scroll, no Giscus requests in embed/RSS views, and the mobile header button.

## 2026-12-23

### Standalone self-verifying HTML proof receipt (📄 PROOF)

- **One-click offline proof receipt on every claim card**: added a **📄 PROOF** button on claim cards in **CONSOLE** and **SWARM** that downloads a standalone, zero-dependency HTML file (`truthbeacon-proof-<hash8>.html`).
- **Live on-device tamper detection**: opening the downloaded `.html` file in any browser — even completely offline or via `file://` — re-computes the SHA-256 of the visible claim text (using Web Crypto with the same pure-JS SHA-256 fallback) and immediately displays a **✓ FINGERPRINT MATCH** or **✕ FINGERPRINT MISMATCH** banner, flagging any post-export edit to the file.
- **Privacy, XSS safety & self-advertising**: private review notes are never included, only safe `http://` / `https://` source URLs are linked, all claim fields are HTML-escaped, and `DEMO` claims prompt before downloading. Each receipt includes **Copy SHA-256**, **🖨 Print / Save PDF** (with clean black-on-white print styles), and an **Open & check in TruthBeacon ↗** portable `#c=` link when exported from an `http(s)` origin.
- No storage changes: `truthbeacon:v1:claims` and all other keys are unchanged and no keys are added. Works completely offline. Service worker cache bumped to `truthbeacon-v1-2026-12-23-html-proof-receipt`.
- Validation: inline JS and `sw.js` `node --check`, `manifest.json` JSON check, new jsdom test (`proof.dom.test.js`: downloads standalone HTML proof receipt, executes the downloaded receipt in a fresh jsdom window to confirm live `MATCH` on unmodified text and `MISMATCH` when the claim text in the file is tampered, verifies XSS escaping of hostile `</script>`/`<img>` payloads, safe `http(s)` source filtering, private notes exclusion, DEMO confirm guard, intact single inline `<script>` in `index.html`, and zero storage changes), plus all 15 existing tests in `/workspace/tb-tests/`.

## 2026-12-22

### Tamper diff & one-click Save / View in ledger inside Check a received broadcast

- **Inline tamper diff in DEPLOY → 05 / CHECK A RECEIVED BROADCAST**: when a pasted message contains both a portable `#c=` link and edited visible text, TruthBeacon now highlights the exact word-level changes (`<del>` removed from the link's fingerprinted text, `<ins>` added in the pasted text) right under the MISMATCH verdict, so quote-tampering is visible at a glance. All diff text is HTML-escaped.
- **One-click Save to my ledger as UNRESOLVED**: when a checked broadcast, **❝ CITE** quote, or `#c=` link returns a verified **MATCH** and is not yet in your ledger, a **Save to my ledger as UNRESOLVED** button appears right below the verdict. Saving preserves sources and tags from `#c=` links, tags the entry `#received`, records a local `CHECKED BROADCAST` or `RECEIVED LINK` provenance event in **History (N)**, and jumps to the highlighted claim in **CONSOLE**. MISMATCH, NO FINGERPRINT, and CANNOT CHECK results never offer a Save button.
- **View in ledger →**: when a checked claim already matches an entry in your ledger, a **View in ledger →** button jumps straight to that claim in **CONSOLE** (clearing any active search, status, or tag filters).
- No storage changes: uses the existing claim shape and `history` array. `truthbeacon:v1:claims` and all other keys are unchanged and no keys are added. Works completely offline. Service worker cache bumped to `truthbeacon-v1-2026-12-22-check-diff-save`.
- Validation: inline JS and `sw.js` `node --check`, `manifest.json` JSON check, new jsdom test (`check-diff-save.dom.test.js`: word-level tamper diff with XSS escaping, one-click save for verified broadcast and `#c=` link with `CHECKED BROADCAST` / `RECEIVED LINK` history, **View in ledger →** jump with filter reset, no Save button on MISMATCH / NO FINGERPRINT, storage keys unchanged), plus all 14 existing tests in `/workspace/tb-tests/`.

## 2026-12-21

### Clickable #tag filters & editable tags in REVIEW / STATUS

- **Tag filter bar in CONSOLE**: whenever any claim in your ledger has tags, a compact **TAGS** chip bar appears below the search/status controls showing every distinct tag with its claim count (case-insensitively grouped, sorted by frequency then name). Click any chip to filter the ledger to that tag, and click it again or press **× Clear** to reset.
- **Clickable `#tag` chips on claim cards**: tags on every claim card in **CONSOLE** and **SWARM** are now interactive buttons instead of static text. Clicking a tag in **SWARM** jumps to **CONSOLE** filtered to that tag.
- **Editable tags in REVIEW / STATUS**: added a **TAGS / COMMA SEPARATED** field to the review dialog, pre-filled with the claim's current tags so you can add, rename, or remove tags after submission. If removing a tag leaves the active tag filter empty, the filter clears automatically.
- **Topic dossiers & duplicate guard**: **🖨 PRINT / PDF** respects the active tag filter and records `tag #<name>` in the dossier scope line; submitting a duplicate claim clears any active tag filter so the highlighted existing claim is always visible.
- No storage changes: uses each claim's existing `tags` array. `truthbeacon:v1:claims` and all other keys are unchanged and no keys are added. Works completely offline. Service worker cache bumped to `truthbeacon-v1-2026-12-21-tag-filters`.
- Validation: inline JS and `sw.js` `node --check`, `manifest.json` JSON check, new jsdom test (`tags.dom.test.js`: hidden bar when untagged, frequency sorting and case-insensitive dedupe, bar and card chip filtering, `aria-pressed` and `× Clear`, SWARM-to-CONSOLE jump, status+tag combination, Print dossier scope line, REVIEW tag editing and stale-filter auto-clear, duplicate guard reset, XSS escaping of hostile tags, storage shape and keys unchanged), plus all 13 existing tests in `/workspace/tb-tests/`.

## 2026-12-18

### Local audit trail: inspect a claim's full History (N) on its card

- Every claim card in **CONSOLE** and **SWARM** now shows a collapsible **History (N)** disclosure whenever the claim has recorded local events (hidden when empty, including demo claims with no history).
- Events are listed newest-first with relative age (hover for the exact America/New_York timestamp), event kind (**REVIEW**, **ATTEST RND NN**, **RECEIVED LINK**, **IMPORTED FEED**, or any custom/legacy type), status transitions (`UNRESOLVED → PROBABLE`), provenance/fingerprint match details, and the recorded reason — so earlier review notes are no longer hidden after a newer review overwrites the top note.
- Saving a review in **REVIEW / STATUS**, running **+ ATTEST ROUND** or **+ RUN LOCAL ROUND**, saving a received `#c=` link, or importing from a JSON Feed updates **History (N)** immediately.
- Strictly local and private: history is never included in portable `#c=` links, embeds, RSS, JSON Feed, CSV, ClaimReview JSON-LD, X posts, share cards, or printed dossiers.
- No storage changes: reads each claim's existing `history` array. `truthbeacon:v1:claims` and all other keys are unchanged and no keys are added. Works completely offline. Service worker cache bumped to `truthbeacon-v1-2026-12-18-claim-history`.
- Validation: inline JS and `sw.js` `node --check`, `manifest.json` JSON check, new jsdom test (`history.dom.test.js`: empty/demo cards omit History, newest-first ordering across review/attest/received-link/imported-feed/unknown events, `etTime` titles, XSS escaping of reasons and feed names, live update after review and swarm attestation without losing prior reasons, privacy checks on portable payload / CSV / ClaimReview / print dossier, storage shape and keys unchanged), plus all existing tests in `/workspace/tb-tests/`.

## 2026-12-16

### Thin evidence: CERTAIN and PROBABLE claims show how many independent sites back them

- Every non-demo claim card now shows **🔗 N sites** in its meta row: the number of distinct web domains among its sources (`www.` and subdomains of the same site count once, e.g. `www.example.com` and `example.com`; country second-level domains such as `.co.uk` / `.gov.uk` are handled). Hover it to see the domains.
- A claim labelled **CERTAIN** or **PROBABLE** with fewer than **2 independent sites** gets a gold **⚠ THIN EVIDENCE** marker, a nudge to add a source from another outlet in REVIEW / STATUS or lower the label. UNRESOLVED and demo claims are never marked.
- The ledger status filter has a new **⚠ THIN EVIDENCE (n)** option with a live count. Adding a second-site source in REVIEW / STATUS clears the marker immediately.
- **🖨 PRINT / PDF** respects the new filter; the dossier scope line reads "THIN EVIDENCE only (CERTAIN/PROBABLE with fewer than 2 independent source sites)".
- No storage changes: derived from each claim's existing `sources`. `truthbeacon:v1:claims` and the other keys are unchanged and no keys are added. Nothing is fetched; works offline. Service worker cache bumped to `truthbeacon-v1-2026-12-16-thin-evidence`.
- Validation: inline JS and sw.js `node --check`, new jsdom test (`thin.dom.test.js`: thin count 2 of 6, site counts 1/2/3/0, demo shows no count, filter shows only thin claims, print scope label, adding a second-site source via review clears it and updates the count, stored claim shape and storage keys unchanged), and the earlier re-check, print, archive, board, follows, shortcuts, X POST, OPML and ClaimReview tests still pass.

## 2026-12-15

### Re-check due: claims you have not looked at in 30+ days surface on their own

- Every non-demo claim card now shows **✓ checked …** in its meta row: how long since its last **REVIEW / STATUS** save or **+ ATTEST ROUND** (or since it was created, if never reviewed). Hover it for the exact timestamp.
- A claim with no review or attestation round in **30+ days** gets a gold **⏰ RE-CHECK DUE** marker. Broadcasting, sharing, printing or importing does not count as a check; only reviewing or attesting does.
- The ledger status filter has a new **⏰ RE-CHECK DUE (n)** option with a live count, listing just the claims due for a fresh look at their sources. Saving a review (or attesting) clears the marker immediately.
- **🖨 PRINT / PDF** respects the new filter; the dossier scope line reads "RE-CHECK DUE only (no review or attestation in 30+ days)".
- Demo entries are never marked due.
- No storage changes: the date is derived from each claim's existing `history` (`manual-review` / `local-attestation` entries) and `createdAt`. `truthbeacon:v1:claims`, `truthbeacon:v1:follows` and `truthbeacon:v1:preImportBackup` are unchanged and no keys are added. Works offline. Service worker cache bumped to `truthbeacon-v1-2026-12-15-recheck-due`.
- Validation: inline JS and sw.js `node --check`, manifest JSON check, new jsdom test (`recheck.dom.test.js`: due count 3 of 6, demo/recently reviewed/new claims excluded, broadcast-only history still due, "checked 45d ago" label, filter shows only due claims, print scope label, saving a review clears due and updates the count, stored claim shape and storage keys unchanged), and the earlier print, archive, board, follows, shortcuts, X POST and OPML tests still pass.

## 2026-12-14

### Print / Save as PDF: a clean paper dossier of your claims

- CONSOLE has a new **🖨 PRINT / PDF** button above the ledger. It prints the claims shown in the ledger (your current search and status filter; DEMO entries are left out) as a plain black-on-white dossier, or saves it as a PDF if you choose **Save as PDF** in the print dialog. **DEPLOY → 02 / RSS + OPEN DATA → 🖨 Print / Save as PDF** prints every non-demo claim, ignoring the filter.
- The dossier has a title, the print time (America/New_York), the scope (filter/search), status counts, the beacon address and a note that statuses are local confidence labels, not independent verification. Each claim shows its status, review rounds, full text, the **full SHA-256 fingerprint**, created/updated times, tags and every source written out in full, so a printed copy or PDF can be checked by hand. A footer explains how to verify: paste the text and SHA-256 into DEPLOY → Check a broadcast, or run `printf %s "claim text" | sha256sum`. Review notes are never printed. Claim cards stay together on one page where possible.
- Pressing Ctrl+P / ⌘P (or the browser's Print menu) on the app also prints this dossier for the claims shown, instead of the dark screen layout. Embed (`?embed=1`) and RSS (`?rss=1`) views print as before.
- If no non-demo claims match, a toast explains and the print dialog is not opened.
- Offline/privacy: built on your device from the local ledger, works offline; nothing is fetched or sent.
- No storage changes: `truthbeacon:v1:claims`, `truthbeacon:v1:follows` and `truthbeacon:v1:preImportBackup` are unchanged and no keys are added. Printing does not change a claim's broadcast count. Service worker cache bumped to `truthbeacon-v1-2026-12-14-print-dossier`.
- Validation: inline JS and sw.js `node --check`, manifest JSON check, local `python3 -m http.server` load check (app, `?go=new`, manifest, sw.js 200), new jsdom tests (dossier is a direct body child; PRINT / PDF prints the 3 non-demo claims with full SHA-256, full sources, ET times and status counts, no review notes, no DEMO; HTML in claim text is escaped; status filter respected and print-all ignores it; Ctrl+P (beforeprint) builds the dossier for the shown claims; afterprint restores the normal layout; no matches and demo-only ledgers give a toast and no print; embed mode not affected; claims and storage keys unchanged), and the earlier archive, board, ClaimReview, followed-beacons, OPML, app-shortcut and 𝕏 POST tests still pass. Not checked: the actual printed/PDF layout in real browsers (headless Chrome PDF capture failed on the box) and phone print dialogs.

## 2026-12-11

### Duplicate guard: the same claim text is not added twice

- Submitting a claim in **CONSOLE → INJECT A CLAIM** now checks the ledger first. If a claim with exactly the same text (after trimming) is already stored, nothing is added. The toast says which status the existing copy has (e.g. "Already in your ledger as CERTAIN — same text, same SHA-256. Not added again."), and if more than one copy already exists it adds the copy count. Duplicates of a DEMO claim are marked [DEMO]. Your typed text and sources stay in the form so you can edit them.
- The existing claim is brought into view: CONSOLE opens, the search box and status filter are cleared so the card is visible, the earliest copy is highlighted, and the page scrolls to it. The existing claim itself is never changed: its status, rounds, notes and sources stay as they were, and newly typed sources are not merged in (add them with REVIEW / STATUS if you want).
- The comparison is exact and case-sensitive, like the SHA-256 fingerprint itself: text that differs only in letter case or inner spacing is still a new claim. Only the submit form is guarded; JSON import/merge, feed imports and saving a received `#c=` link keep their existing duplicate rules (saving a received claim already skips a fingerprint already in the ledger).
- No storage changes: `truthbeacon:v1:claims`, `truthbeacon:v1:follows` and `truthbeacon:v1:preImportBackup` are unchanged, no keys are added, and duplicates already stored from earlier versions are left in place. Service worker cache bumped to `truthbeacon-v1-2026-12-11-duplicate-guard`.
- Validation: inline JS and sw.js `node --check`, manifest JSON check, new jsdom tests (new claim still saved and form reset; exact duplicate with surrounding spaces not added; toast names the existing status; typed text kept; search/filter cleared and existing card highlighted; existing claim untouched; case-different text saved as new; multiple copies report the count and highlight the earliest; DEMO duplicate marked [DEMO]; no new storage keys and claim shape unchanged; submit button re-enabled), and the earlier archive, board, ClaimReview, followed-beacons, OPML, app-shortcut and 𝕏 POST tests still pass.

## 2026-12-04

### QR codes: scan a claim from screen or paper to fingerprint-check it

- Every claim card has a new **▦ QR** button (after ▣ CARD). It opens a dialog with a QR code of the claim's portable `#c=` check link. Scanning it with a phone camera opens TruthBeacon, which fingerprint-checks the claim and offers to save it as UNRESOLVED (the existing received-claim flow). The dialog shows the QR version, module size, error-correction level and link size, and warns when the code is dense (version 20 or higher) so you show it full-screen or print it at least 8 cm wide.
- **Download PNG** saves `truthbeacon-qr-<first 8 hex of SHA-256>.png`: a crisp black-on-white code with a 4-module quiet zone and a caption `TruthBeacon · STATUS · SHA-256 <12 hex>`, for posters, flyers, slides and stickers. **Copy link** copies the same portable link.
- **DEPLOY → 01 / GRID EMBED → ▦ Beacon QR** shows and downloads (`truthbeacon-qr-beacon.png`) a QR code of the beacon's own address, for self-advertising offline.
- Built-in QR encoder (byte mode, versions 1–40, error correction M when it fits in the smallest version, otherwise L, automatic mask choice). No library, CDN or network request. Links over 2,953 bytes cannot fit in one QR code: the dialog says so, hides the code, disables Download and points to ↗ SHARE / ❝ CITE / 𝕏 POST. DEMO claims ask before making a code. Review notes are never included (the link is the same portable payload as ↗ SHARE).
- No storage changes: `truthbeacon:v1:claims`, `truthbeacon:v1:follows` and `truthbeacon:v1:preImportBackup` are unchanged and no keys are added. Making or downloading a QR code does not change a claim's broadcast count. Service worker cache bumped to `truthbeacon-v1-2026-12-04-qr-codes`.
- Validation: inline JS and sw.js `node --check`, manifest JSON check, local `python3 -m http.server` load check (index, manifest, sw.js, icons 200). Encoder decoded with zxing-cpp for 750 test strings covering every version 1–40 at L and 626 strings covering every version 1–40 at M, plus Unicode text, with no failures. Headless Chrome end-to-end: ▦ QR dialog renders, the on-screen canvas and the labelled PNG both decode to exactly `portableURL(claim)`, opening that link shows the received dialog with FINGERPRINT MATCH, the over-capacity case disables Download, ▦ Beacon QR encodes the base URL, and there were no console errors. Not yet scanned with a real phone camera.

## 2026-12-03

### ClaimReview structured data: fact-check markup for blogs and search engines

- Every claim card has a new **{ } CLAIMREVIEW** button (after ❝ CITE). It copies a schema.org `ClaimReview` snippet: a short HTML comment plus a `<script type="application/ld+json">` tag with `claimReviewed` (the claim text), `datePublished` (the claim's last update), `url` (the portable `#c=` check link), `itemReviewed` (a `Claim` whose `appearance` lists the claim's safe http(s) sources, up to 10), `author` (a `Person` with a blank `name` for you to fill in) and `reviewRating`: CERTAIN = 3, PROBABLE = 2, UNRESOLVED = 1 (`bestRating` 3, `worstRating` 1), with `alternateName` set to the status and a `ratingExplanation` that says it is the author's own local confidence label after N review rounds, not independent verification, plus the claim's SHA-256. Review notes are never included. DEMO claims ask before copying. If the clipboard is unavailable, the existing copy dialog opens.
- **DEPLOY → 02 / RSS + OPEN DATA → Download ClaimReview JSON-LD** saves all non-demo claims (every status) as `truthbeacon-claimreview.jsonld` (`application/ld+json`, one `@context` with an `@graph` of ClaimReview objects). With no non-demo claims, a toast explains and no file is made.
- Escaping: the JSON is written with `<`, `>`, `&`, U+2028 and U+2029 as `\u003c`, `\u003e`, `\u0026`, `\u2028`, `\u2029`, so claim text such as `</script><script>…` cannot leave the script tag and the snippet stays valid JSON. Sources go through the existing `safeURL()` check; `javascript:`, `data:` and invalid sources are left out.
- Offline/privacy: generated entirely on your device and works offline. Nothing is fetched, loaded or sent; schema.org is only named as the `@context` string. Embed mode (`?embed=1`), portable boards (`#b=`), `?go=` shortcuts, the share target and the other exports are unchanged.
- No storage changes: `truthbeacon:v1:claims`, `truthbeacon:v1:follows` and `truthbeacon:v1:preImportBackup` are unchanged, and no new keys are added. Copying or downloading ClaimReview markup does not change a claim's broadcast count. Service worker cache bumped to `truthbeacon-v1-2026-12-03-claimreview`.
- Validation: inline script syntax check (node), sw.js syntax check, manifest JSON check, local `python3 -m http.server` load check (200 for the app, `?go=new` and every shell file), new jsdom tests (snippet has exactly one script tag and a hostile claim containing `</script><script>`, `&`, `<!--` and U+2028 stays inside it with no raw `<`/`>`/`&` in the JSON; parsed JSON-LD has the right type, claim text, date, blank author, rating 3/2/1 with alternateName, safe-source appearance only and a `#c=` url that decodes back to the claim; the snippet pasted into a separate page parses to one ld+json script and the following content survives; no review notes; DEMO asks first; bulk file is an escaped `@graph` of the non-demo claims; demo-only ledger gives a toast and no file; nothing fetched; claims unchanged and no new storage keys; the app page still parses into one intact inline script; `?embed=1` unaffected), and the earlier archive, board, followed-beacons, OPML, 𝕏 POST and app-shortcut tests still pass. Not checked: Google's Rich Results Test or Schema Markup Validator (ClaimReview rich results are limited by Google to eligible fact-check publishers, so search display is not guaranteed), how blog platforms (WordPress, Blogger, Substack, Medium) handle pasted script tags, and real clipboard behavior on phones.

## 2026-12-02

### Archive sources: preserve evidence on the Wayback Machine

- Every claim card's **Sources** list now shows each source on its own line with two small links: **🗄 Save snapshot** opens the Internet Archive's Wayback Machine save page (`https://web.archive.org/save/<url>`) so you can preserve the page as it is today, and **Archived copies** opens the list of earlier snapshots (`https://web.archive.org/web/*/<url>`), so you can still show the evidence if the page is edited or removed. Cards with at least one web source also get a **🗄 ARCHIVE** button (next to 𝕏 POST) that opens Save for the first source and explains in a toast how to save the others.
- The **Received claim** dialog (portable `#c=` links) now lists sources one per line with an **Archived copies** link next to each, so whoever receives a claim can check whether its evidence was preserved.
- Links are built only from sources that pass the existing `safeURL()` check (http/https). The address is normalized by the browser's URL parser (spaces, quotes, `<`/`>` and non-ASCII characters are percent-encoded), the `#` part is dropped, and the result is HTML-escaped. `javascript:`, `data:` and invalid sources get no link. Every link opens in a new tab with `rel="noopener noreferrer"` and has an `aria-label` naming the source's host (e.g. "Save a Wayback Machine snapshot of the source on example.org (opens archive.org in a new tab)").
- Offline/privacy: plain links only. The app loads nothing from archive.org (no fetch, no image, no script) and nothing is sent anywhere until you open a link and confirm on archive.org. The links show offline too, but archive.org needs a connection. Embed mode (`?embed=1`), portable boards (`#b=`), `?go=` shortcuts and the share target are unchanged.
- No storage changes: `truthbeacon:v1:claims`, `truthbeacon:v1:follows` and `truthbeacon:v1:preImportBackup` are unchanged, and no new keys are added. Archiving does not change a claim's broadcast count. Service worker cache bumped to `truthbeacon-v1-2026-12-02-archive-sources`.
- Validation: inline script syntax check (node), sw.js syntax check, manifest JSON check, local `python3 -m http.server` load check (200 for the app, `?go=new` and every shell file), new jsdom tests (Save snapshot / Archived copies links with the exact encoded Wayback URLs for https and http sources, fragment dropped, new tab with noopener noreferrer, aria-label names the host; no links and no ARCHIVE button for `javascript:`/`data:`/invalid-only or source-less claims; ARCHIVE opens Save for the first safe source with a toast; nothing fetched from archive.org; claims unchanged and no new storage keys; Received claim dialog shows Archived copies for safe sources only; `?embed=1` claim beacon unaffected), and the earlier board, followed-beacons, OPML, 𝕏 POST and app-shortcut tests still pass. Not checked: real snapshots on archive.org (save rate limits, sites that block archiving, login prompts), pop-up blockers on real phones/browsers, and screen-reader output on real devices.

## 2026-12-01

### App shortcuts: jump straight to writing or checking a claim

- The installed app now has four **app shortcuts** (new `shortcuts` list in manifest.json): **New claim**, **Check a broadcast**, **Search ledger** and **Deploy beacon**. Long-press the TruthBeacon icon on Android, or right-click it in the Windows/ChromeOS taskbar or macOS dock (Chromium/Edge installs), to open the app on that screen.
- Each shortcut is a plain link (`./?go=new`, `./?go=check`, `./?go=search`, `./?go=deploy`), so the links also work in a normal browser tab or bookmark. **New claim** opens CONSOLE and focuses the claim box; **Check a broadcast** opens DEPLOY and focuses the broadcast-check box, so you can paste text and its SHA-256 at once; **Search ledger** focuses search; **Deploy beacon** opens the DEPLOY tab. `?go` is then removed from the address bar, while other parameters and the `#` part stay. Unknown values are ignored, `?embed=1` / `?rss=1` modes are unaffected, and share-target text (`?text=`) still loads alongside.
- Offline: the shortcut links open the cached app shell (the service worker already serves the cached index.html for in-scope navigations with a query). No new files. Nothing loads from outside; no tracking.
- No storage changes: `truthbeacon:v1:claims`, `truthbeacon:v1:follows` and `truthbeacon:v1:preImportBackup` are unchanged, and no new keys are added. Service worker cache bumped to `truthbeacon-v1-2026-12-01-app-shortcuts`.
- Validation: inline script syntax check (node), sw.js syntax check, manifest JSON check, local `python3 -m http.server` load check (200 for the app, `?go=new`, `?go=check` and every shell file), new jsdom tests (4 in-scope shortcuts with existing icons and share_target kept; each `?go` link selects the right tab and focuses the right field and removes `?go`; other params/hash kept; unknown value ignored; embed mode unaffected; share prefill still works with `?go`; no new storage keys), and the earlier board, followed-beacons, OPML and 𝕏 POST tests still pass. Not checked: the shortcut menu on a real installed app (Android launcher, Windows/macOS/ChromeOS), how many shortcuts each platform shows, and offline launch on a real device.

## 2026-11-30

### 𝕏 POST: broadcast a claim on X in one tap

- Every claim card has a new **𝕏 POST** button (next to ❝ CITE). It opens X's own post composer (`https://x.com/intent/post`) in a new tab, pre-filled with a short quote of the claim, its status with the note "local label, not independent verification", the first 12 characters of its SHA-256, and the same portable `#c=` link that ↗ SHARE and ❝ CITE use, so anyone who taps it can open and fingerprint-check the claim in their own browser.
- The text is cut to fit X's 280-character limit: long claims end with "…", and characters X counts double (CJK, emoji and similar) are counted double, leaving room for the link. Review notes are never included. DEMO claims ask for confirmation first.
- Nothing is posted until you press Post on X. The app loads nothing from X; it only opens a link in a new tab (`noopener,noreferrer`), with no tracking. Opening the composer adds 1 to the claim's broadcast count (↗), the same as a share or copy does today, even if you then close the X tab without posting.
- No storage changes: `truthbeacon:v1:claims`, `truthbeacon:v1:follows` and `truthbeacon:v1:preImportBackup` are unchanged (only the existing `broadcasts` / `lastBroadcastAt` fields are updated). Service worker cache bumped to `truthbeacon-v1-2026-11-30-x-post`.
- Validation: inline script syntax check (node), sw.js syntax check, manifest JSON check, local `python3 -m http.server` load check (200 for the app and every shell file), new jsdom tests (button on every card, composer URL and tab options, quote/status/short-hash text, link matches the portable claim link and opens with a fingerprint match, no notes, broadcast count +1, a 2,000-character CJK/emoji claim stays within 280, DEMO cancel opens nothing), and the earlier board, followed-beacons and OPML jsdom tests still pass. Not checked: a real post on X, how X counts the text in its composer, and pop-up blockers on real phones/browsers.

## 2026-11-27

### Link previews and install icons: the beacon shows itself when shared

- Sharing the app address anywhere (X, Facebook, LinkedIn, Discord, Slack, Signal, iMessage…) now shows a **preview card** instead of a bare link: new Open Graph and Twitter card tags in index.html, with the title "MONSTRUM // TruthBeacon", a short description (free, local-first, SHA-256 fingerprints, broadcast checks, RSS/JSON Feed, embeddable beacons, no account/backend/tracking) and a new 1200×630 image **og-image.png** with alt text. A canonical link points at https://creatorscarz69.github.io/truthbeacon/. Claim and embed links (`#c=`, `#b=`, `?embed=1`) get the same app card, since previews cannot read the part after #; no claim text is put in any tag.
- **Install icons:** new PNG icons **icon-192.png**, **icon-512.png**, a padded **icon-maskable-512.png** (safe zone for round/squircle launchers) and **apple-touch-icon.png** (180×180, for "Add to Home Screen" on iPhone/iPad), all drawn from the existing MONSTRUM mark. manifest.json now lists the SVG and PNG icons with separate `any` and `maskable` purposes (the SVG was marked both, which crops the mark on some launchers) and has a stable `id`. The icons are cached by the service worker for offline use.
- **Discoverability:** new **robots.txt** (allow all, points at the sitemap) and **sitemap.xml** for the live address.
- No behavior or storage changes: `truthbeacon:v1:claims`, `truthbeacon:v1:follows` and `truthbeacon:v1:preImportBackup` are unchanged. No external resources, no server, no tracking. Service worker cache bumped to `truthbeacon-v1-2026-11-27-link-previews`.
- Validation: manifest JSON check, sw.js syntax check, HTML head check (one set of tags, absolute image URL), local `python3 -m http.server` load check (200 for the app, every new file and every file in the service-worker shell list), and a visual check of the preview image and maskable icon. The preview card on each social site has not been checked yet.

## 2026-11-26

### Portable beacon board: embed your latest CERTAIN claims anywhere

- DEPLOY panel **01 / GRID EMBED** has a new **PORTABLE BOARD / LATEST CERTAIN CLAIMS INSIDE THE LINK** snippet with **Copy portable board** and **Open board ↗**. The existing `?embed=1` Grid Beacon reads the *viewer's* browser storage, so visitors on another site see "Awaiting your first CERTAIN claim". The board carries your latest non-demo CERTAIN claims (up to 3, newest first) inside the iframe link (`?embed=1#b=…`), so every visitor on any site sees the same claims.
- The board shows each claim's label and text (first 240 characters), then checks each fingerprint in the visitor's browser: **FINGERPRINT MATCH #…** in green or **FINGERPRINT MISMATCH** in red for each claim, plus a summary line that screen readers announce ("3 of 3 fingerprint(s) match…" or "1 of 3 claim(s) do NOT match…"). Each claim has **Open + check ↗**, a portable `#c=` link that opens the Received claim dialog so the visitor can save it as UNRESOLVED. The board also shows the date the snapshot was made, says the labels are the sender's local labels and not independent verification, and has a **Copy embed** button so it can be passed on.
- The board includes each claim's text, SHA-256, label, sources and tags, but never review notes. DEMO, PROBABLE and UNRESOLVED claims are left out. If the claims would make the link longer than 12,000 characters, the older ones are dropped. The iframe height fits the number of claims. With no CERTAIN claims, the snippet is empty, Open board is hidden, and Copy explains why. Damaged, wrong-version, empty, over-long or over-3-claim board links show "damaged or incomplete" and nothing else. It is a snapshot: copy it again after you add CERTAIN claims.
- No storage changes: `truthbeacon:v1:claims`, `truthbeacon:v1:follows` and `truthbeacon:v1:preImportBackup` are unchanged. The board stores nothing in the visitor's browser. No server, no tracking, no background polling. Internal: the claim-link check is now shared by single-claim links and board links (same rules). Service worker cache bumped to `truthbeacon-v1-2026-11-26-portable-board`.
- Validation: JS syntax check, manifest JSON check, local `python3 -m http.server` load check (200 for the app, shell files, `?embed=1` and `?embed=1#b=…`), plus jsdom tests of the real page: the snippet holds the 3 newest non-demo CERTAIN claims with no notes and a height that fits; Copy portable board copies it; claims storage untouched; opened in a fresh browser with empty storage, the board shows 3 claims, all MATCH, with Unicode and HTML escaped, valid per-claim `#c=` links and a working Copy embed, and stores nothing; an "Open + check" link opens the Received claim dialog with MATCH; an edited claim shows MISMATCH and the summary warns; damaged, wrong-version, empty, over-3, blank-text and over-long links are rejected; three 2,000-character claims stay under the length cap; with no CERTAIN claims nothing is copied. Single-claim `#c=` embeds, the local `?embed=1` Grid Beacon, and the earlier follows and OPML tests still pass. Not yet checked in a real browser.

## 2026-11-25

### Share your grid: followed beacons as OPML

- DEPLOY panel **02 / RSS + OPEN DATA** can now export and import the followed-beacons list as **OPML 2.0**, the subscription-list format feed readers use. Beacons can hand each other their whole list of followed feeds in one file instead of one `?follow=` link at a time.
- **↓ Export list (OPML)** (next to **Check all** under FOLLOWED BEACONS) downloads `truthbeacon-follows.opml` with one `<outline type="rss">` per followed beacon: its label and feed address only. Check times and new-item counts stay on this device. Labels and addresses are XML-escaped. With an empty list, a toast explains this and nothing is downloaded.
- **↑ Import followed list (OPML)** (always shown, below the feed field) reads an OPML file from another beacon or a feed reader, including nested folders. The same address rules as Fetch + review apply: only https:// (or http://localhost) feed addresses are kept; fragments are dropped; `javascript:`, plain http, embedded credentials and over-long addresses are skipped and counted. Feeds you already follow are skipped, and the 50-beacon limit is kept. You see the counts ("N new, N already followed, N skipped") and confirm first. Imported beacons appear as "Last checked: never". **Nothing is fetched and no claims change** until you press Check for new or Check all. Files over 1 MB or that are not OPML are rejected and nothing changes. Results appear in the existing status line, which screen readers announce; both buttons have descriptions.
- Fix: a followed beacon saved with no new-item count (`lastNewCount: null`) was read back as 0 ("0 new at last check"). It now stays empty.
- `truthbeacon:v1:follows` shape unchanged (imported entries use the same `{url,label,addedAt,lastCheckedAt,lastNewCount}` fields, with `lastCheckedAt` and `lastNewCount` set to null). `truthbeacon:v1:claims` unchanged. No server, no tracking, no background polling. Service worker cache bumped to `truthbeacon-v1-2026-11-25-opml-grid`.
- Validation: JS syntax check, manifest JSON check, local `python3 -m http.server` load check (200 for the app, shell files and a `?follow=` link), Node tests of the OPML logic taken from the real file (export escaping of `&`, `<`, quotes and apostrophes; date; empty list; merge dedupe incl. fragments; unsafe addresses skipped; entry shape; null new-item count kept as null), plus jsdom tests of the real page (export is well-formed OPML that parses back with the original labels and leaves out check times; re-importing your own export adds nothing; canceled import changes nothing; mixed list with nested folders, duplicates, `javascript:`, http and credential addresses adds only the safe new feeds and fetches nothing; HTML, malformed, empty, JSON and over-1 MB files rejected; 50-beacon cap reported; empty list downloads nothing), and the earlier follows tests still pass. Not yet checked in a real browser.

## 2026-11-24

### Followed beacons list

- DEPLOY panel **02 / RSS + OPEN DATA** now remembers the beacons you follow. When **Fetch + review** reads a feed successfully and you confirm the import (or it has nothing new), its address is saved under **FOLLOWED BEACONS**, below the FOLLOW ANOTHER BEACON field, with the feed's title, its address, when it was last checked and how many new items that check found.
- Each followed beacon has **Check for new** and **Unfollow**. **Check all** checks every followed feed one after another. Every check uses the same fetch, fingerprint check, dedupe, confirmation and pre-import backup as Fetch + review, so nothing is imported until you confirm. Progress and a final summary ("Checked N followed beacon(s): … read, … could not be read, … new claim(s) found") appear in the existing status line, which screen readers announce. Buttons are disabled while a check runs and have labels that name the beacon (e.g. "Check Alpha Beacon for new claims").
- If you cancel the confirmation, a feed you do not follow yet is not added. A feed you already follow just gets its check time and new-item count updated. Unfollow asks first and keeps every claim already imported.
- Stored only on this device in the new key `truthbeacon:v1:follows` (array of `{url,label,addedAt,lastCheckedAt,lastNewCount}`, up to 50, no duplicates). A missing or malformed value counts as an empty list and is not overwritten until you follow a feed. The same address rules as Fetch + review apply (https://, or http://localhost); fragments and addresses with embedded credentials are not stored. Nothing is checked in the background: there is no polling, no tracking and no server.
- `truthbeacon:v1:claims` shape unchanged. Service worker cache bumped to `truthbeacon-v1-2026-11-24-followed-beacons`.
- Validation: JS syntax check, manifest JSON check, local `python3 -m http.server` load check (200 for the app and all shell files), Node tests of the follows logic taken from the real file (parse/normalize of missing, malformed and junk entries; dedupe incl. fragments; 50-entry cap; label cleanup and 120-char cap; add then update keeps `addedAt`; remove; URL rules: https and localhost allowed; http, `javascript:`, `data:`, `file:`, credentials and over-long addresses rejected; no polling), plus jsdom tests of the real page with fake fetch and confirm (malformed key ignored; confirmed import followed and listed with accessible labels; Check for new adds no duplicates; canceled import not followed; Check all runs in order and reports failures; Unfollow keeps claims). Not yet checked in a real browser.

## 2026-11-23

### Follow another beacon (JSON Feed import)

- DEPLOY panel **02 / RSS + OPEN DATA** has a new **FOLLOW ANOTHER BEACON / JSON FEED URL** field with **Fetch + review**. Paste the address of a published `truthbeacon-feed.json` (or any JSON Feed 1.1) and its items come into your ledger as **UNRESOLVED** claims, tagged `from-feed`, so you review them yourself. Beacons can now pick up each other's published claims: a first step from single beacons to a grid.
- **↑ Import JSON** now also accepts a JSON Feed file, not just a TruthBeacon backup.
- **Follow links:** `?follow=https://…/truthbeacon-feed.json` opens DEPLOY with the feed address filled in. Nothing is fetched until you press **Fetch + review**. The parameter is then removed from the address bar.
- Every fingerprint is checked on this device first. Items whose text does not match their SHA-256 (or whose portable link and feed hash disagree) are skipped and counted. Items already in your ledger (same fingerprint) are skipped. Items with no fingerprint are imported and their notes say so. You see the counts and confirm before anything is saved. The current ledger is copied to `truthbeacon:v1:preImportBackup` first, and no local claims are deleted.
- The other beacon's label is written in each claim's notes and history (`imported-feed`), never adopted. Only http/https sources are kept (up to 10). At most 500 items and 2 MB per feed. Fetches send no cookies and no referrer; only https:// addresses (and http://localhost) are allowed. The feed host must allow cross-origin reads (GitHub Pages does); otherwise download the file and use ↑ Import JSON.
- `truthbeacon:v1:claims` shape unchanged (new claims use the existing fields). Service worker cache bumped to `truthbeacon-v1-2026-11-23-follow-feed`.
- Validation: JS syntax check, manifest JSON check, local `python3 -m http.server` load check, plus Node tests using the app's real `jsonFeed` output (round trip incl. Unicode and Markdown characters; UNRESOLVED, round 0 and `from-feed` tag; sender label in notes; private notes, `javascript:` sources and demos not carried; dedupe against the ledger; edited text skipped; link vs feed hash disagreement skipped; content-text fallback without a link; generic feed without hashes; unreadable and over-long items skipped; URL scheme rules). Not yet checked in a real browser.

## 2026-11-20

### Check anything: links, ❝ CITE quotes and broadcasts

- DEPLOY panel **05 / CHECK A RECEIVED BROADCAST** now accepts every format TruthBeacon shares, not just the plain broadcast text: portable claim links (`#c=…`, including `?embed=1#c=…` embed links and links pasted inside other text), **❝ CITE** Markdown quotes (the escaping is undone so the exact claim text is checked), plain broadcasts (LF or CRLF), or plain text plus a SHA-256. Before today, CITE quotes and links could not be checked here.
- Cross-check: if the paste has both a link and visible text (a CITE quote, or a broadcast followed by its link), both are fingerprint-checked **and** compared with each other. A quote that was edited while the original link was left intact now shows as MISMATCH instead of passing. A SHA-256 typed in the second field overrides the one in the paste, and a note appears if it differs from the one stored in the link.
- Clearer results: a headline verdict (✓ MATCH, ✕ MISMATCH, ○ NO FINGERPRINT, ! CANNOT CHECK) then one line per check, with a colored border (green, red or gold) and the same words in text, so the result does not rely on color. It is still announced by the existing `aria-live` status region. Damaged links and malformed hashes get a specific message. **Ctrl/⌘ + Enter** in the paste box and **Enter** in the hash field run the check.
- Read-only and local: nothing is uploaded or written to storage. `truthbeacon:v1:claims` shape unchanged. Service worker cache bumped to `truthbeacon-v1-2026-11-20-verify-anything`.
- Known limit: CITE removes trailing spaces at the ends of lines, so a claim whose lines ended in spaces shows MISMATCH from its quote alone. Its `#c=` link still checks correctly.
- Validation: JS syntax check, manifest JSON check, local `python3 -m http.server` load check, plus Node tests (link only: match, wrong hash, no hash; damaged link; CITE round trip with the app's real `citeMarkdown` incl. Markdown characters, headings/lists, backslashes and Unicode; edited CITE quote with an intact link; broadcast with a link, LF and CRLF; plain text with an upper-case hash; malformed hash; empty input; typed hash overriding the link hash; text that differs from its link; `?embed=1#c=` links). Not yet checked in a real browser.

## 2026-11-19

### JSON Feed 1.1 open-data export

- DEPLOY panel **02 / RSS + OPEN DATA** has a new **Download JSON Feed** button. It saves `truthbeacon-feed.json`, a standard [JSON Feed 1.1](https://jsonfeed.org/version/1.1) that feed readers, static-site tools and scripts can use without parsing XML.
- Same entries as RSS: non-demo CERTAIN claims, newest first. Each item has a stable `urn:truthbeacon:claim:<id>` id, the claim text plus "local label, not independent verification" note, a portable `#c=` link (opens and fingerprint-checks the claim on any device, unlike the device-local `#claim=` link), created/updated dates, tags, the first http/https source as `external_url`, and a `_truthbeacon` extension with status, SHA-256, round count and http/https sources (up to 10).
- Privacy: private review notes are not included, and non-http(s) sources such as `javascript:` are dropped. If there are no non-demo CERTAIN claims, a toast explains this and nothing is downloaded.
- Read-only: nothing is written to storage. `truthbeacon:v1:claims` shape unchanged. Service worker cache bumped to `truthbeacon-v1-2026-11-19-json-feed`.
- Validation: JS syntax check, manifest JSON check, local `python3 -m http.server` load check, plus Node tests (feed version and home URL, CERTAIN-only and demo exclusion, newest-first order, notes and unsafe sources excluded, `external_url` and tags, whitespace-collapsed titles, portable link round trip with Unicode, empty feed). Not yet checked in a real browser.

## 2026-11-18

### ❝ CITE: Markdown claim citations

- Every claim card has a new **❝ CITE** button. It copies a ready-to-paste Markdown citation for forums, GitHub issues, Reddit, wikis and notes: the claim text as a quote block, its status (marked as a local confidence label, not independent verification), the round count, the full SHA-256, http/https sources (up to 10), tags, and a portable `#c=` link to **open, fingerprint-check and optionally save** the claim.
- Safe to paste: Markdown characters in the claim (`*`, `_`, `[`, `]`, `<`, `>`, backticks, `|`, `~`, and heading/list markers at the start of a line) are escaped, so a claim can't add links, HTML or formatting it didn't have. Non-http(s) sources such as `javascript:` are dropped. Spaces and parentheses in links are percent-encoded so they don't break.
- If the clipboard is blocked, the existing copy dialog opens instead. DEMO claims ask for confirmation first.
- Read-only: nothing is written to storage and the broadcast count is not changed. `truthbeacon:v1:claims` shape unchanged. Service worker cache bumped to `truthbeacon-v1-2026-11-18-cite`.
- Validation: JS syntax check plus Node tests (Markdown escaping incl. heading/list markers and HTML, unsafe source dropped, URL encoding of spaces/angle brackets/parentheses, singular/plural rounds, optional sources/tags, CRLF handling, Unicode kept). Not yet checked in a real browser.

## 2026-11-17

### Send to beacon: share target + bookmarklet

- **Share menu capture:** the web app manifest now declares a `share_target`. Once TruthBeacon is installed as an app (Android, ChromeOS and other browsers that support Web Share Target), it shows up in the device Share menu. Sharing text or a link from another app opens the console with the claim form filled in.
- **Bookmarklet:** new DEPLOY panel **06 / SEND TO BEACON** with a draggable **⇪ Send to TruthBeacon** bookmarklet and a **Copy bookmarklet** button. Select text on any page, click the bookmark, and the selected text plus the page address open in the claim form.
- How it works: links like `?text=…&url=…&title=…` (or `?share-target=1&…`) fill the claim text (max 2,000 characters) and add the link to Sources. Only http/https links are accepted. If the shared text contains a link and no separate URL was sent, the link is moved to Sources. If there is no text, the title is used. If you are already typing a different claim, you are asked before it is replaced. The query is then removed from the address bar.
- Nothing is saved until you press **Submit**. `truthbeacon:v1:claims` shape unchanged. Embed/RSS modes are unaffected. Service worker cache bumped to `truthbeacon-v1-2026-11-17-share-target`.
- Validation: JS syntax check plus Node tests (no-op without parameters, URL moved out of text, unsafe `javascript:` URL rejected, title fallback, 2,000-character cap, empty share, bookmarklet output round trip). Not yet checked in a real browser or on an installed Android app.

## 2026-11-16

### PNG share cards

- Every claim card has a new **▣ CARD** button. It draws a 1200×630 PNG share card on your device (status badge, the claim text wrapped and cut with … if long, a short SHA-256, the round count, a "not independent verification" note, and the beacon's address) and saves it as `truthbeacon-claim-<first 12 hash chars>.png`. Post it anywhere images travel: social feeds, chats, slides.
- On touch devices that support sharing files, the card goes to the device share sheet with the claim's portable link; elsewhere it downloads. DEMO claims ask for confirmation first. Uses only the built-in canvas, no external fonts, services or tracking.
- Read-only: nothing is written to storage and the broadcast count is not changed. `truthbeacon:v1:claims` shape unchanged. Service worker cache bumped to `truthbeacon-v1-2026-11-16-share-card`.
- Validation: JS syntax check plus Node tests (text wrapping incl. long words, Unicode, line limit with ellipsis; full card drawing against a stub canvas). Not yet checked in a real browser (headless Chrome on the build box hangs).

## 2026-11-13

### Portable claim embeds

- Every claim card has a new **⧉ EMBED** button. It copies an iframe (`?embed=1#c=…`) that shows that one claim on any website. The claim travels inside the link, so every visitor sees the same claim, not whatever is in their own browser's ledger. (The existing site-wide `?embed=1` beacon still reads the visitor's own local ledger.)
- The **Claim Beacon** shows the sender's local label, the text (cut to 240 characters), and a fingerprint check run on the visitor's device: FINGERPRINT MATCH, MISMATCH, or none supplied. It also has free TruthBeacon attribution, **Open + check ↗** (opens the normal Received claim dialog), and **Copy embed** so other people can embed it again.
- Embed mode no longer opens the Received claim dialog inside an iframe. Damaged embed links show a safe notice. DEMO claims ask for confirmation before you copy an embed.
- Read-only: nothing is written to storage. `truthbeacon:v1:claims` shape unchanged. Service worker cache bumped to `truthbeacon-v1-2026-11-13-claim-embed`.
- Validation: JS syntax check plus Node tests (embed URL round trip with Unicode, HTML escaping in the iframe code, mode/fragment layout). Not yet checked in a real browser.

## 2026-11-12

### Open-data CSV export

- DEPLOY panel **02 / RSS + OPEN DATA** has a new **Download CSV** button. It saves `truthbeacon-claims.csv` with every non-demo claim (all statuses, newest first): id, status, text, sha256, rounds, tags, sources, createdAt, updatedAt, broadcasts and a portable `#c=` link. It opens straight in spreadsheets and open-data tools.
- Private review notes and history are left out. Demo claims are excluded, the same as RSS. Shows a toast and saves nothing when there are no non-demo claims.
- Built for spreadsheets: UTF-8 with BOM, CRLF line endings, RFC 4180 quoting. Any cell that starts with `=`, `+`, `-`, `@`, a tab or a carriage return gets a leading `'` so spreadsheets cannot run it as a formula. This means such a cell no longer matches the claim's SHA-256 exactly; use JSON export or the fingerprint check when you need exact text.
- Read-only: nothing is written to storage. `truthbeacon:v1:claims` shape unchanged. Service worker cache bumped to `truthbeacon-v1-2026-11-12-csv`.
- Validation: JS syntax check plus Node tests of the CSV output (quoting, embedded quotes/newlines, formula guard, demo exclusion, ordering, Unicode).

## 2026-11-11

### Portable claim links

- **Share** on a claim now uses a portable link (`#c=…`) that carries the claim itself: text, SHA-256, sender's label, up to 10 sources and tags, as base64url UTF-8 JSON in the URL fragment. Recipients no longer need the same local ledger for the link to work. Fragments are never sent to the web server.
- Opening a `#c=` link shows a **Received claim** dialog: re-hashes the text on-device and shows FINGERPRINT MATCH / MISMATCH, the sender's label, sources (http/https only, escaped) and tags, and notes if the text is already in your ledger.
- **Save to my ledger as UNRESOLVED** adds it (deduped by hash) with a `received` tag, a note recording the sender's label and fingerprint result, and a `received-link` history entry. The sender's label is never adopted. Nothing is saved unless you press the button.
- Old `#claim=<id>` deep-links still resolve. `truthbeacon:v1:claims` shape unchanged (new records use existing fields). Malformed or oversized links (over 2,000 characters of text) are rejected with a toast.
- Service worker cache bumped to `truthbeacon-v1-2026-11-11-portable`.
- Validation: JS syntax check plus Node tests of encode/decode (Unicode round trip, URL-safe alphabet, bad status, damaged/wrong-version/oversized links). A full 2,000-character non-ASCII claim makes a fragment of about 5,500 characters, so very long claims may be cut off by some chat apps.

## 2026-11-10

### Check a received broadcast

- DEPLOY panel **05 / CHECK A RECEIVED BROADCAST**: paste a TruthBeacon broadcast (or claim text plus a SHA-256) and press **Check fingerprint**. The app strips the status prefix, reads the `SHA-256:` line, re-hashes the text on-device and reports MATCH or MISMATCH (with the computed hash).
- If the exact text is already in the local ledger, the result also shows its local status.
- Without a hash, it shows the computed fingerprint so you can compare by hand. Handles Windows line endings and upper-case hashes.
- Read-only: nothing is written to storage. `truthbeacon:v1:claims` shape unchanged. Service worker cache bumped to `truthbeacon-v1-2026-11-10-check`.
- Validation: JS syntax check plus Node tests of broadcast parsing (round trip, edited text mismatch, separate hash field, CRLF).

## 2026-11-09

### JSON import / merge restore

- DEPLOY panel now has **↑ Import JSON** next to Export JSON. Pick a `truthbeacon-claims.json` backup (a plain claim array or `{ "claims": [...] }`).
- Merge, never replace: new ids are added; for an id that already exists, the copy with the newer `updatedAt` wins (history entries combined); older or identical copies are left alone. No local claims are deleted.
- Shows a confirm prompt with counts (new / newer / unchanged) before writing, saves the current ledger to `truthbeacon:v1:preImportBackup` first, and reports the result inline. Malformed files change nothing. Disabled when storage is read-only.
- Imported records go through the same `normalize()` migration as stored data, so older backups (`verified`/`disputed` statuses, `broadcastCount`) upgrade safely. Existing hashes are preserved; run the fingerprint check after importing.
- Service worker cache bumped to `truthbeacon-v1-2026-11-09-import`. `truthbeacon:v1:claims` shape unchanged.
- Validation: JS syntax check plus Node tests of the merge (add, newer-wins, older-kept, wrapped object, invalid file).

## 2026-11-06 (evening, America/New_York)

### MONSTRUM console rewrite + local swarm + deployment hub

- Replaced the cyan card-style TruthBeacon interface found on disk with a near-black, monospace MONSTRUM console: CONSOLE / SWARM / DEPLOY tabs, status metrics, dense ledger and persistent node bar. No Base44 screenshots were available; implemented the supplied interface/behavior specification, not a pixel-perfect screenshot reconstruction.
- CONSOLE: character-counted claim submission, SHA-256 fingerprinting (Web Crypto plus equivalent pure-JS fallback), UNRESOLVED defaults, review/status dialog, evidence URLs, reason/history log, search/filter and three labeled demos on a fresh ledger.
- SWARM: explicit local/simulated attestation rounds, per-claim reasons, confirmed batch rounds, PROBABLE at 2 / CERTAIN at 4. No AI, peers or independent verification are represented as real.
- DEPLOY: restyled Grid Beacon (`?embed=1` / `#embed`) with free attribution, iframe preview/copy, RSS/open-data (`?rss=1` / `#rss`), RSS XML download, app share, JSON backup and fingerprint checks. Demo data is excluded from RSS and embed signals.
- Preserved `truthbeacon:v1:claims`; mapped old statuses without discarding claims/notes, added missing fields and a one-time raw pre-migration backup. Parse failures disable writes rather than wiping user data.
- Broadcast includes text, local-confidence disclaimer, sources and hash. Kept Web Share / clipboard deep-links with explicit local-data limitations; added manual-copy fallback. No automatic publishing or external services.
- Updated manifest and angular icon. Bumped offline cache to `truthbeacon-v1-2026-11-06-monstrum`, with scoped cache cleanup and offline query-mode navigation support.
- Added accessible keyboard tabs, responsive layouts, source-link protocol validation and HTML/XML escaping. Updated README with storage, deployment and truth-label limitations.
- Existing automatic improvement routine is external to these files and was not altered by this pass.
- Validation: 58 mocked behavior/SHA-256/storage/service-worker assertions passed, plus JS syntax and manifest/SVG/generated-RSS parsing. Real-browser visual/device checks remain outstanding.

## 2026-11-06

### Open-data RSS of verified claims

- Header control **RSS / open data** builds a valid RSS 2.0 XML document from claims with `status === 'verified'` (newest `updatedAt` first): title (truncated), deep-link, guid, RFC-822 `pubDate`, description (notes + sources), and category tags.
- Dialog offers **Copy RSS** + **Download XML** (`truthbeacon-verified.xml`), matching the Export JSON / embed-dialog pattern.
- Open-data endpoint view via `?rss=1` or `#rss`: minimal page with readable `<pre>` plus Copy / Download (static hosts cannot set RSS Content-Type; documented inline).
- Service worker `CACHE_VERSION` bumped to `truthbeacon-v1-2026-11-06`. localStorage claim shapes unchanged.

## 2026-11-05

### Scaffold

- Created standalone static PWA under `/workspace/artifacts/`: `index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`, `CHANGELOG.md`.
- Claims CRUD in `localStorage` (`truthbeacon:v1:`): id, text, status, tags, createdAt, updatedAt, sources, notes.
- Verification workflow (mark verifying / verified / disputed with reason).
- Broadcast via Web Share API with clipboard deep-link fallback (`#claim=<id>`).
- Dark, accessible, mobile-friendly UI; PWA hooks (manifest, theme-color, Apple meta); versioned offline app-shell cache.
- Seeded 1–2 clearly labeled `[DEMO]` claims plus **Clear demo data**.
- Optional polish: JSON export, keyboard shortcuts (`N`, `/`), broadcast count + last-broadcast stamp.

### First improvement — Embeddable Grid Beacon widget

- Embed mode via `?embed=1` or `#embed`: compact strip showing the latest **verified** claim teaser, “Powered by TruthBeacon — free local truth beacon”, **Open**, and **Copy embed** (iframe snippet pointing at this page with `embed=1`).
- Main UI **Get embed code** control opens a dialog with the same iframe snippet for self-advertising / embedding in the wider web grid.
