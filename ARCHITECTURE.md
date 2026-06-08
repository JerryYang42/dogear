# Dogear — Tech Stack & Implementation

This document turns the product vision in [`README.md`](./README.md) into a concrete technical design. It is grounded in an investigation of what already exists, what's actually achievable per device, and where the real walls are.

---

## 1. What already exists (and why Dogear still has to be built)

There is no product that does what Dogear does. The closest thing is a **hand-assembled DIY stack**, and a couple of reader apps that solve one slice each.

- **The known DIY recipe: Syncthing + KOReader + Calibre-Web.** Syncthing does peer-to-peer file transfer between devices, KOReader provides the reading experience with a progress-sync plugin, and Calibre-Web acts as the library / OPDS server. Calibre's own wireless protocol goes a step further than OPDS — it's a two-way link where you push books to a device and reading progress flows back. This genuinely works and covers most of the sync goals. The catch: it only works **on KOReader**, not the native readers — and getting KOReader onto a Kindle means jailbreaking and replacing Amazon's reading software. ([nicholaslyz](https://nicholaslyz.com/blog/2023/10/17/syncing-my-kindle-with-calibre-web-koreader-and-syncthing/), [getbookshelves](https://getbookshelves.app/guides/koreader-calibre-sync-bookshelves/))
- **Reader apps with built-in sync (e.g. Readest).** Readest does Calibre integration plus KOReader-protocol sync to keep progress, notes, and highlights aligned across devices. But it's a reader, syncing within the KOReader-protocol world — it does not talk to native Apple Books or the native Kindle reader. ([App Store](https://apps.apple.com/app/id6738622779))
- **Apple Books is a dead end, by Apple's design.** Apple only syncs reading position via iCloud, across Apple devices on the same account — iCloud setup is *required* even for that. There is no public API for an external tool to read or write your position in Apple Books. Readers have asked for cross-ecosystem resume for years and concluded it isn't possible there; one developer with a 2,095-day streak ultimately abandoned Apple Books for Audiobookshelf specifically because Books makes importing your own content hard and exposes no API, whereas Audiobookshelf has a real one. ([Apple](https://support.apple.com/en-euro/guide/books/ibks5f526382), [Cory Dransfeldt](https://www.coryd.dev/posts/2025/automating-my-reading-progress-updates))

**The takeaway that shapes the whole architecture:** the only way to *own* reading position is to read through clients that speak an open protocol Dogear can host the server for. That means **Readest on iPhone/iPad** and **KOReader on Kindle** — and walking away from both Apple Books and the stock Kindle reader. Dogear is the orchestration, position-ownership, and focus layer that the DIY stack lacks — not new reader plumbing.

---

## 2. The open protocol that makes this possible: KOReader Sync (kosync)

KOReader's progress-sync plugin talks to a small, self-hostable HTTP server (commonly "kosync"). This is the keystone of Dogear.

**Why it's the right hook:**

- It's an **open, documented, RESTful protocol** — register/login, then `PUT`/`GET` progress keyed by a document identifier.
- **Both ends Dogear cares about speak it.** KOReader speaks it natively. Readest added support for pointing at a *custom, self-hosted* kosync server. ([Readest issue #1729](https://github.com/readest/readest/issues/1729))
- **Multiple open-source server implementations already exist** to fork or embed:
  - [`koreader/koreader-sync-server`](https://github.com/koreader/koreader-sync-server) — the official reference, Lua/OpenResty (considered heavyweight).
  - [`nperez0111/koreader-sync`](https://github.com/nperez0111/koreader-sync) — TypeScript, SQLite, ~1000 lines in one file; notably exposes an extra "list all synced documents (with metadata)" endpoint that is ideal for mapping progress back to library books.
  - [`b1n4ryj4n/koreader-sync`](https://github.com/b1n4ryj4n/koreader-sync) — Python (FastAPI + TinyDB), Docker for arm/amd64.
  - [`jberlyn/kosync-dotnet`](https://github.com/jberlyn/kosync-dotnet) — .NET + LiteDB, with an admin management API.

**How matching works (and why it's finicky).** The server does not store filenames or file contents. It identifies "the same book on two devices" by a **content hash** — a partial MD5 computed from sampled byte ranges of the file. KOReader calls this *binary* matching; Readest calls the same thing *file content* matching. Both ends must be set to this mode, and they must be reading **byte-identical files**, or the hashes diverge and sync silently fails. ([protocol/hash detail](https://github.com/koreader/koreader-sync-server), [matching-mode gotcha](https://www.ereadersforum.com/threads/koreader-sync-and-readest-cross-device-progress-sync-on-the-xteink-x4-ios-and-android.13434/))

A representative progress record (field names are the API's, paraphrased):

```
document    : "<32-char content hash>"
percentage  : 0.42
progress    : "<position pointer>"   // EPUB: an xpath into the doc; PDF: a page reference
device      : "iPhone"
device_id   : "<opaque per-device id>"
metadata    : { filename, title, authors }   // optional; sent when enabled
```

The `metadata` field is the bridge: when present, Dogear can tie a content hash to a real title/author and therefore to a Calibre book.

---

## 3. Hard constraints (the honest limits)

These are not bugs to fix later — they are properties of the ecosystems, and the design accepts them up front.

| Constraint | Consequence for Dogear |
|---|---|
| **Native Kindle reader exposes no progress API.** Same wall as Apple Books. | Owning position on Kindle *requires* KOReader on the device, which requires a jailbreak. A stock Kindle degrades to **file delivery only** — books arrive, but there's no resume. |
| **Apple Books exposes no progress API.** | Already dropped. iPhone/iPad reading goes through Readest (no jailbreak needed). |
| **Hash matching needs byte-identical files + matching mode.** | Dogear must deliver the *exact same file* to every device that should share a position, and compute KOReader's hash itself to pre-map books. |
| **Position pointers are format-specific.** An EPUB xpath and a PDF page number are different position spaces. | The same *title* as EPUB on the phone and PDF on the Kindle are **two separate position tracks**. Dogear standardizes on **one format per title across devices where position sync matters** (default: EPUB everywhere it's supported). |
| **kosync (open server path) syncs position only.** Highlights/notes ride a separate, app-account path. | Dogear treats **position + reading history as the in-scope sync**; annotations are explicitly out of scope for v1. |

---

## 4. Architecture

```
                ┌──────────────────────────┐
                │          Calibre          │  source of truth for FILES
                │   (Win 11 / macOS)        │  via calibredb + ebook-convert
                └─────────────┬─────────────┘
                              │  read / export / convert
                ┌─────────────▼─────────────┐
                │           DOGEAR           │  source of truth for POSITION
                │  ┌──────────────────────┐  │
                │  │ kosync server        │◄─┼── progress push/pull (open protocol)
                │  ├──────────────────────┤  │
                │  │ OPDS feed (curated)  │◄─┼── active books only (also enforces focus cap)
                │  ├──────────────────────┤  │
                │  │ orchestrator + sched │  │  send/remove, convert, map hashes, rewards
                │  ├──────────────────────┤  │
                │  │ SQLite state         │  │  books · devices · progress · focus · events
                │  └──────────────────────┘  │
                └──────┬──────────────┬───────┘
            push/pull  │              │  push/pull
          ┌────────────▼───┐   ┌──────▼─────────────┐
          │    Readest     │   │  Kindle (KOReader) │
          │  iPhone / iPad │   │   jailbroken       │
          └────────────────┘   └────────────────────┘
```

Dogear is a single, always-on service (run it on a home server, NAS, or one of the desktops). It owns position, curates which books are reachable, and does the file lifecycle. Calibre stays the file library; the readers stay dumb clients that just speak the open protocol.

---

## 5. Recommended tech stack

The guiding bias: **one language, embedded/self-contained, Docker-deployable, leans on tools that already exist.**

### Primary recommendation — Python

| Layer | Choice | Why |
|---|---|---|
| **Runtime / service** | Python 3.12 + FastAPI + Uvicorn | A working FastAPI kosync implementation already exists to fork (`b1n4ryj4n`); FastAPI also gives the OPDS feed and any local API cheaply. |
| **kosync server** | Fork/port a kosync impl into the same app | Keeps position-sync in-process so it can read/write the same SQLite state the orchestrator uses. |
| **Calibre interface** | `calibredb` (list/export/metadata) + `ebook-convert` (format conversion), shelled out | Calibre's CLI is stable and language-agnostic; no need to reverse-engineer its DB. Calibre being Python also means its libraries are importable if needed. |
| **Hashing** | Reimplement KOReader's partial-MD5 in Python | Lets Dogear pre-compute each book's content hash and map it to a Calibre ID *before* a device ever syncs. |
| **State store** | SQLite (via SQLModel/SQLAlchemy) | Single file, zero-admin, perfect for a personal self-hosted tool. |
| **Scheduler** | APScheduler (in-process) or a systemd/launchd/Task Scheduler timer | Drives periodic sync passes, focus-cap enforcement, reward checks. |
| **File delivery → iPhone/iPad** | Curated **OPDS feed** served by Dogear; Readest pulls via its OPDS/Calibre integration | No jailbreak, no cloud account required, and limiting the feed to active books *is* the focus mechanism. |
| **File delivery → Kindle (KOReader)** | A Syncthing folder or Calibre wireless / OPDS that KOReader pulls | Matches the proven DIY pattern; Dogear just decides *what* goes in the folder. |
| **File delivery → Kindle (stock fallback)** | Send-to-Kindle (email) or USB | One-way only; no position sync. |
| **Rewards / notifications** | Local desktop notification + optional ntfy/Discord webhook | Precedent exists ([`KOReaderPyLink`](https://github.com/donkevlar/KOReaderPyLink) ships Discord notifications). Keep it quiet and optional. |
| **Packaging / deploy** | Docker Compose | The entire self-hosted reading ecosystem standardizes on this. |

### Alternative — TypeScript / Node

Worth considering if you'd rather build on the **nicest existing kosync server**. [`nperez0111/koreader-sync`](https://github.com/nperez0111/koreader-sync) is single-file TypeScript on SQLite and already exposes a documents-with-metadata endpoint — close to what Dogear's mapping layer needs out of the box. Trade-off: you'd shell out to Calibre's Python CLI from Node anyway, so you lose the "Calibre is Python" affinity. Pick this only if the team is stronger in TS than Python.

---

## 6. Data model (SQLite, first cut)

- **`book`** — Calibre book id, title, authors, the canonical content hash(es) per delivered format, source path.
- **`device`** — id, name, kind (`readest` | `koreader-kindle` | `kindle-stock`), kosync device_id, focus cap.
- **`placement`** — which book is currently on which device, in which format, delivered-at, removed-at.
- **`progress`** — book id, device id, percentage, position pointer, furthest-seen, updated-at (the canonical record Dogear owns).
- **`history`** — append-only log of state transitions: started, progressed, finished, set-aside, resumed.
- **`event`** — reward/celebration events emitted to the user.
- **`review`** — optional post-finish rating/notes (Phase 5).

Dogear's job on each sync pass: pull kosync progress, resolve `document` hash → `book`, write the furthest position into `progress`, append to `history`, then evaluate focus caps and reward triggers.

---

## 7. Implementation phases

**Phase 0 — Foundations.** Calibre CLI wrapper (list, metadata, export, convert). SQLite schema. KOReader partial-MD5 hashing, verified against a real KOReader-synced file so the hashes actually match.

**Phase 1 — Position ownership (the core value).** Embed the kosync server. Connect Readest and KOReader-on-Kindle to it. Resolve `document` hashes to Calibre books via the metadata field + precomputed hashes. Store and reconcile furthest position + history. *This is the milestone that proves the whole thesis: "Dogear owns the place."*

**Phase 2 — File lifecycle.** Curated OPDS feed of active books for Readest; Syncthing/wireless folder for KOReader. `send` and `remove` commands, with on-the-fly format conversion (EPUB-first policy for position consistency).

**Phase 3 — Focus cap.** Per-device in-progress limit, enforced *through delivery* — a device simply doesn't receive (and the OPDS feed doesn't list) a new active book once it's at its cap. Soft-block with a clear message, per the README.

**Phase 4 — Momentum.** Reward events on finish / streak / clearing a device back to focus. Quiet local notifications. No punishment paths exist in code.

**Phase 5 — Reviews (later).** Optional, non-blocking post-finish prompt; store in `review` and `history`.

---

## 8. Open questions to settle before Phase 1

1. **Where does Dogear run?** It must be always-on for sync to feel automatic. Home server/NAS is ideal; a desktop is fine if it's usually on.
2. **EPUB-everywhere, or accept split tracks?** Defaulting to EPUB on both Readest and KOReader keeps a single position track per title. Confirm no title *needs* PDF on one device and EPUB on another.
3. **Stock Kindle in scope at all?** If you're willing to jailbreak for KOReader, position sync on Kindle is real. If not, Kindle is delivery-only and the README's "resume anywhere" promise applies to iPhone/iPad fully and Kindle partially.
4. **Reverse proxy / TLS.** kosync clients prefer HTTPS; plan an Nginx/Caddy proxy if Dogear is reachable beyond localhost.
