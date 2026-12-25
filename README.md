# MONSTRUM / TruthBeacon

A free, static, local-first claim ledger with a dark console interface. No accounts, backend, analytics, paid APIs, external fonts or dependencies.

## Run

```sh
python3 -m http.server 8080 --directory /workspace/artifacts
```

Open `http://localhost:8080/`. Opening `index.html` directly also works for the local ledger, but HTTP localhost / HTTPS is recommended for clipboard, Web Share and service workers. Storage belongs to the exact browser + origin (scheme/hostname/port). Changing the port does not migrate the browser's data.

## Workspace

- **CONSOLE**: submit up to 2,000 characters, optional source URLs and tags. SHA-256 fingerprints the exact trimmed submitted text. New claims are **UNRESOLVED**, round 0. Search/filter the ledger (by text, status, or clickable `#tag` chips), review status, preserve notes, edit tags and source URLs in **REVIEW / STATUS**, share, export JSON, or clear only demos. Expand **History (N)** on any reviewed, attested, received, or imported claim card to inspect its local newest-first audit trail (status transitions, round counts, provenance, and past review reasons; never shared or exported in public feeds).
- **SWARM**: local attestations only, not a real peer network or an AI verifier. A round increments the local round counter; 2 rounds can promote UNRESOLVED to **PROBABLE**, 4 to **CERTAIN**. Per-claim optional reasons and batch-round confirmations log events in each claim's `history`. Review may assign any label independently. Repetition and cryptographic hashing do not establish truth; CERTAIN is a local confidence label, never independent verification.
- **DEPLOY**: copy an iframe, preview the Grid Beacon, open RSS/open data, copy/download RSS XML, share the app, export or import/merge JSON, check SHA-256 fingerprint integrity, install the offline PWA when supported.
- Bottom node bar shows connection state, local status counts and last claim-share time in America/New_York. “Online” describes the browser connection, not a server or actual peer network.

Three `[DEMO]` entries illustrate statuses on a fresh ledger with distinct ages, hashes and round counts. Demos are omitted from the public embed teaser and RSS. They remain in full JSON backups until cleared. Previously cleared demos are not re-seeded.

Keyboard: Arrow Left/Right, Home/End navigate tabs; `N` focuses claim input; `/` focuses search. Standard Tab and visible focus rings work throughout.

App shortcuts: once installed, long-press (Android) or right-click (desktop taskbar/dock) the TruthBeacon icon for **New claim**, **Check a broadcast**, **Search ledger** and **Deploy beacon**. They also work as plain links: `?go=new`, `?go=check`, `?go=search`, `?go=deploy` (e.g. `https://creatorscarz69.github.io/truthbeacon/?go=check`) and work offline once the app has been opened.

## Grid / RSS / broadcasting

- `?embed=1` or `#embed`: compact Grid Beacon, latest non-demo CERTAIN claim, MONSTRUM / TruthBeacon free attribution, Open and Copy embed.
- `?embed=1#c=…`: portable **Claim Beacon** for one claim (copy it with **⧉ EMBED** on any claim card). The claim is carried in the link, so every visitor sees the same claim, with an on-device fingerprint check. The label shown is the sender's local label, not independent verification.
- `?embed=1#b=…`: portable **Beacon Board** with your latest CERTAIN claims (up to 3) carried inside the link, so it shows the same claims on any site, each fingerprint-checked in the visitor's browser. Get it from **DEPLOY → 01 / GRID EMBED → Copy portable board**. It is a snapshot (copy it again after adding CERTAIN claims); review notes and DEMO claims are never included.
- `?rss=1` or `#rss`: minimal RSS/open-data generator; Copy RSS / Download XML produces RSS 2.0 for non-demo CERTAIN entries, with notes, sources, tags, hashes, dates and deep-links. Static hosting serves HTML here, **not** an RSS Content-Type endpoint. Publish the downloaded XML separately if you need a feed-reader URL; it is a snapshot, not automatically updated.
- **Link previews:** sharing the app address (or any of its links) on X, Facebook, LinkedIn, Discord, Slack, Signal, iMessage and similar shows a TruthBeacon preview card (`og-image.png`, 1200×630) with the title and a short description, via Open Graph and Twitter card tags. The tags and canonical address point at the live site, https://creatorscarz69.github.io/truthbeacon/; change them in the `<head>` of index.html if you host your own copy. `robots.txt` and `sitemap.xml` help search engines find the site. The preview is a static picture of the app, never a claim: no claim data leaves the device.
- Claim Share uses Web Share when supported; otherwise copies text, confidence disclaimer, sources, fingerprint and `#claim=<id>` deep-link. Clipboard refusal opens a manual-copy dialog. A canceled device share does not count as a broadcast. Broadcast count means a successful handoff/copy, not delivery or views.
- Claim shares use a **portable link** (`#c=…`) that carries the claim text, fingerprint, label, sources and tags inside the URL fragment, so it works on any device. The recipient sees a Received claim dialog with an on-device fingerprint check and can choose **Save to my ledger as UNRESOLVED**; the sender's label is shown but never adopted. Older `#claim=<id>` links still only resolve in a browser that already has that claim. App-share/copy-URL controls do not publish data.
- **Follow another beacon:** in DEPLOY → 02, paste another beacon's published JSON Feed URL (from **Download JSON Feed**, hosted anywhere that allows cross-origin reads, such as GitHub Pages) and press **Fetch + review**, or import the feed file with **↑ Import JSON**. Share `?follow=<feed URL>` links so others can fill that field in one click (nothing is fetched until they press the button). Items are fingerprint-checked on the device; mismatches and duplicates are skipped; the rest are saved as UNRESOLVED with the tag `from-feed` and the sender's label in notes, after a confirmation and a pre-import backup.
- **Followed beacons:** every feed you fetch successfully (imported after confirmation, or nothing new) is remembered on this device in `truthbeacon:v1:follows` and listed under **FOLLOWED BEACONS** in DEPLOY → 02 with its last check time and new-item count. Use **Check for new** per feed, **Check all** (one feed at a time, each with its own confirmation), or **Unfollow** (imported claims are kept). Nothing is checked in the background and nothing is imported without your confirmation. A missing or malformed list is treated as empty; at most 50 feeds.
- **Share your grid (OPML):** under FOLLOWED BEACONS, **↓ Export list (OPML)** saves `truthbeacon-follows.opml` (feed addresses and labels only) in the subscription-list format feed readers use. **↑ Import followed list (OPML)** (always shown, below the feed field) reads another beacon's list or a feed reader's OPML export, adds its https:// feed addresses to your followed list after you confirm, and fetches nothing until you press Check for new or Check all.
- Embeds read storage in the viewer's browser. Cross-site storage may be partitioned or blocked, so public visitors do not see your browser's ledger. A public static host makes the shell reachable, but does not publish/sync local data. No public live synchronization is claimed.

## Storage / migration / backup

The original `truthbeacon:v1:claims` key is retained. Status migration: `verified` → `certain`, `disputed` → `probable`, `unverified` / `verifying` → `unresolved`. Original text, notes, sources and extra fields are retained. Missing hashes, round counts and canonical `broadcasts` (from `broadcastCount` where present), timestamps and arrays are filled. New records include `id`, `text`, `status`, `hash`, `hashAlgorithm`, `rounds`, `tags`, `createdAt`, `updatedAt`, `sources`, `notes`, `broadcasts`, `lastBroadcastAt`, `demo` and review `history`.

Before changing a valid existing stored ledger, its raw JSON is retained once in `truthbeacon:v1:preMonstrumBackup`. Malformed stored data is not overwritten; writes are disabled with a visible error. If storage is blocked or full, changes are not silently accepted. Export JSON regularly; browser data can be deleted or evicted. Restore with **↑ Import JSON** in DEPLOY: it merges a backup into the current ledger (new ids added, newer `updatedAt` wins on matching ids, nothing deleted), asks for confirmation with counts, and first saves the current ledger to `truthbeacon:v1:preImportBackup`. Multiple tabs refresh via storage events, but simultaneous edits are not transactionally merged.

SHA-256 uses Web Crypto when available and an equivalent UTF-8 pure-JavaScript SHA-256 fallback otherwise. The fingerprint check detects text/hash mismatches, not whether a claim is true. Existing fingerprints are preserved, never silently rewritten.

`sw.js` caches the shell for offline use; navigations use network-first with an offline shell fallback, including query modes. Service workers require localhost or HTTPS. The current cache is `truthbeacon-v1-2026-12-11-duplicate-guard`; activation only clears older TruthBeacon caches. Refresh once online to pick up an update.

## Scope

All changes are static files. Nothing is published or sent automatically. This application cannot schedule background improvement work itself; an existing assistant routine, if configured, is managed outside these files. No routine configuration is changed by this rewrite.

## Validation (2026-11-06 evening, America/New_York)

JavaScript syntax checks passed. Manifest JSON and icon SVG parse successfully. A temporary Node VM / DOM-mock regression harness passed 58 assertions covering hashes (including Unicode and crypto fallback), submission, migration/no-data-loss guards, status rounds, review notes, demo removal, clipboard share accounting, embed/RSS modes, keyboard tab handling and service-worker offline routing/cache scope. Generated RSS also parsed as XML. No real-browser visual, install, Web Share or cross-site iframe-storage testing was performed; device/browser behavior still needs a smoke test.

## Checking a broadcast you received

Open **DEPLOY → 05 / CHECK A RECEIVED BROADCAST**, paste the shared message, a **❝ CITE** Markdown quote, a portable claim link (`#c=…`, including `?embed=1#c=…` embed links), or the claim text and its SHA-256, and press **Check fingerprint** (or Ctrl/⌘ + Enter). If the paste contains both a link and visible text, both are checked and compared, so a quote that was edited while the link was left intact shows as a MISMATCH together with a word-level inline diff showing what changed between the link's fingerprinted text and the pasted text. The result is labelled MATCH, MISMATCH, NO FINGERPRINT or CANNOT CHECK, with a colored border and the same words in text. On a verified MATCH, you can press **Save to my ledger as UNRESOLVED** to keep it locally with a `CHECKED BROADCAST` / `RECEIVED LINK` history entry, or **View in ledger →** if the claim is already in your ledger. A MATCH means the text has not been edited since it was fingerprinted; it does not prove the claim is true or who wrote it. The check runs locally and stores nothing unless you choose to save.

## Open-data CSV

**DEPLOY → 02 / RSS + OPEN DATA → Download CSV** saves non-demo claims (all statuses) as `truthbeacon-claims.csv` for spreadsheets and open-data portals. Columns: id, status, text, sha256, rounds, tags, sources, createdAt, updatedAt, broadcasts, link (a portable `#c=` link). Review notes and history are not included. If a cell starts with `=`, `+`, `-` or `@`, it gets a leading `'` so a spreadsheet won't run it as a formula. Use Export JSON for a full, exact backup.


## JSON Feed

**DEPLOY → 02 / RSS + OPEN DATA → Download JSON Feed** saves `truthbeacon-feed.json`, a [JSON Feed 1.1](https://jsonfeed.org/version/1.1) of the same entries as RSS (non-demo CERTAIN claims, newest first). Many feed readers and scripts accept it. Each item has the claim text, a portable `#c=` link that opens and fingerprint-checks the claim, created/updated dates, tags, the first http/https source as `external_url`, and a `_truthbeacon` block with status, SHA-256, round count and http/https sources. Unlike RSS, private review notes are left out. It is a snapshot: publish the file on any static host to give feed readers a URL.

## Share cards (PNG)

Press **▣ CARD** on any claim to save a 1200×630 image of it (status, text, short SHA-256, rounds and the beacon address), made on your device. On phones that can share files it opens the share sheet instead. Nothing is uploaded or stored.

## Send to beacon (share target + bookmarklet)

- Installed as an app on Android or ChromeOS, TruthBeacon appears in the system **Share** menu: share text or a link to it and the claim form opens pre-filled.
- On desktop, open **DEPLOY → 06 / SEND TO BEACON** and drag **⇪ Send to TruthBeacon** to your bookmarks bar. Select text on any page and click it.
- You can also link directly: `https://creatorscarz69.github.io/truthbeacon/?text=YOUR+CLAIM&url=https://source.example`. Nothing is saved until you press Submit.

## Markdown citations

Press **❝ CITE** on any claim to copy a Markdown quote of it with its status, rounds, SHA-256, sources, tags and a portable link that lets readers re-check the fingerprint. Paste it into a forum post, GitHub issue, Reddit comment or notes app. Formatting characters in the claim are escaped. Nothing is uploaded or stored.

## Post on X

Press **𝕏 POST** on any claim to open X's post composer in a new tab with a short quote, the status (a local label, not independent verification), a short SHA-256 and a portable link that lets readers re-check the fingerprint. Long claims are shortened to fit 280 characters. Nothing is posted until you press Post on X, and the app loads nothing from X.

## Archive sources (Wayback Machine)

Open **Sources** on any claim card: every http(s) source has **🗄 Save snapshot** (opens `https://web.archive.org/save/<url>` so you can preserve the page as evidence) and **Archived copies** (opens `https://web.archive.org/web/*/<url>` to see earlier snapshots). Cards with at least one such source also get a **🗄 ARCHIVE** button that opens Save for the first source. People who open a portable claim link (`#c=…`) see **Archived copies** next to each source in the Received claim dialog. These are plain links opened in a new tab; the app loads nothing from archive.org and stores nothing new. `javascript:`, `data:` and other non-web sources get no links.

## ClaimReview structured data (JSON-LD)

Press **{ } CLAIMREVIEW** on any claim card (next to ❝ CITE) to copy a schema.org `ClaimReview` snippet: an HTML comment plus a `<script type="application/ld+json">` tag you can paste into a blog post or page so search engines can read your fact-check markup. It contains the claim text (`claimReviewed`), the date the claim was last updated (`datePublished`), the portable `#c=` check link (`url`), the claim's safe http(s) sources as `itemReviewed.appearance`, and a rating mapped from the status: CERTAIN = 3, PROBABLE = 2, UNRESOLVED = 1 (out of 3), with `alternateName` set to the status and a `ratingExplanation` saying it is the author's own local confidence label, not independent verification. `author.name` is left blank: type your name in before publishing. Review notes are never included. `<`, `>` and `&` in the JSON are written as `\u003c`, `\u003e` and `\u0026`, so claim text cannot close the script tag. **DEPLOY → 02 / RSS + OPEN DATA → Download ClaimReview JSON-LD** saves all non-demo claims as `truthbeacon-claimreview.jsonld` (an `@graph` of ClaimReview objects). Everything is generated on your device; nothing is sent or stored.

## Print / Save as PDF

Press **🖨 PRINT / PDF** above the CONSOLE ledger to print the claims you see (current search and status filter; DEMO entries left out) as a clean black-on-white dossier, or pick **Save as PDF** in the print dialog. Each claim shows its status, review rounds, full text, full SHA-256 fingerprint, created/updated times (America/New_York), tags and sources written out in full, with a footer explaining how to verify a fingerprint by hand. **DEPLOY → 02 / RSS + OPEN DATA → 🖨 Print / Save as PDF** prints every non-demo claim. Ctrl+P / ⌘P on the app prints the same dossier. Review notes are never printed; nothing is fetched or sent.

## QR codes (scan to check)

Press **▦ QR** on any claim card (next to ▣ CARD) to show a QR code of the claim's portable `#c=` check link. Point a phone camera at it: the link opens TruthBeacon, fingerprint-checks the claim (SHA-256) and offers to save it as UNRESOLVED, exactly like a shared link. **Download PNG** saves a print-ready image with a caption (status and short SHA-256) for posters, flyers or slides; **Copy link** copies the same link. **DEPLOY → 01 / GRID EMBED → ▦ Beacon QR** makes a QR code of the beacon's own address. The QR encoder is built into the page: nothing is fetched, uploaded or tracked, and it works offline. Links longer than 2,953 bytes (very long claims with many sources) do not fit in one QR code; the dialog says so and points to ↗ SHARE / ❝ CITE. DEMO claims ask first; review notes are never included.

## Scannable verification card (2026-12-25)

Press **▦ SCAN CARD** on any claim card in CONSOLE or SWARM to download a 1200×1200 PNG (`truthbeacon-scan-<hash12>.png`) showing the claim, its status, the full SHA-256, created and card-made times (America/New_York), source counts, a QR code of the claim's portable `#c=` check link, and the beacon address `creatorscarz69.github.io/truthbeacon/`. Post it on X, Discord, Reddit or print it: anyone can scan the QR code with a phone camera to open TruthBeacon, fingerprint-check the claim and optionally save it as UNRESOLVED. If the check link is too long for one QR code, the card is still made with a note instead of the code. On phones that can share files it opens the share sheet instead. Review notes are never included, and nothing is uploaded or stored.

## Duplicate guard

If you submit a claim in **CONSOLE** whose text is exactly the same as one already in your ledger (after trimming spaces), it is not added again. A toast tells you the status of the existing copy, the ledger shows that claim highlighted, and your text stays in the form so you can edit it. The existing claim is not changed. The check is case-sensitive, just like the SHA-256 fingerprint.

## Re-check due

Truth ages. Each claim card shows "✓ checked …", the time since its last REVIEW / STATUS save or ATTEST round (or creation). After 30 days without one it is marked ⏰ RE-CHECK DUE, and the ledger filter **⏰ RE-CHECK DUE (n)** lists exactly those claims so you can re-open their sources. Nothing new is stored; it is computed from each claim's history.

One source is not a consensus. Each claim card shows "🔗 N sites", the number of distinct web domains among its sources. A CERTAIN or PROBABLE claim backed by fewer than 2 independent sites is marked ⚠ THIN EVIDENCE, and the ledger filter has a ⚠ THIN EVIDENCE option (also used by PRINT / PDF). Add a source from another outlet in REVIEW / STATUS to clear it. Nothing is stored or fetched for this.

## Standalone proof receipts

Press **📄 PROOF** on any claim card to download a standalone, zero-dependency HTML receipt (`truthbeacon-proof-<hash8>.html`). Anyone can double-click it offline in a browser to re-check the SHA-256 fingerprint of the visible claim text (showing **MATCH** or **MISMATCH** if the file was edited), print it cleanly, or follow its **Open & check in TruthBeacon ↗** `#c=` link. Private review notes are never included.

## Copy the Link, comments and books (2026-12-24)

**🔗 Copy the Link** (top right of the header) copies `https://creatorscarz69.github.io/truthbeacon/` plus the current path, with query parameters and the hash removed. On phones and other devices with `navigator.share`, a **↗ Share** button appears beside it.

**Comments** at the bottom of the page use [Giscus](https://giscus.app), which stores comments as GitHub Discussions on `creatorscarz69/truthbeacon`. Nothing is loaded from giscus.app until the comments section scrolls into view or you press **Show comments**, and it never loads in the embed or RSS views. Commenters sign in with GitHub, and moderation happens in GitHub Discussions. Comments are opinions, not verification.

Giscus setup:
1. Discussions must be enabled on `creatorscarz69/truthbeacon` (`gh repo edit creatorscarz69/truthbeacon --enable-discussions`). Done on 2026-12-24.
2. The repository owner installs the Giscus app at https://github.com/apps/giscus: click **Install**, choose the account, select **Only select repositories** → `truthbeacon`, then **Install**. Until then the comments area shows a short note linking to the Discussions instead of the comment box.
3. Configuration in `index.html`: `data-repo-id="R_kgDOVvDKCQ"`, `data-category="Announcements"`, `data-category-id="DIC_kwDOVvDKCc4DOSS4"`, `data-mapping="pathname"`. Announcements means only maintainers and Giscus can start new threads.

**Books by the author**: Richard Paul Shover II (writing as Boris Scarz Sanctuary Wolf). *A Scar Upon Creation... 33 degrees of Cipher* (Eternal Scars Saga) https://wolfscar5.gumroad.com/l/clhamu and *The Garden of Eve* (mature content, 18+) https://wolfscar5.gumroad.com/l/etogb.
