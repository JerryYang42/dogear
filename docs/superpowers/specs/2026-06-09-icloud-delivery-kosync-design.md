# Dogear — iCloud Delivery + kosync Tracking Design

*Date: 2026-06-09*

Locked decisions feeding this design:

- **Progress tracking:** kosync server hosted by Dogear — single source of truth, full granularity (no compromise).
- **Reachability:** kosync exposed over **public HTTPS** (behind a reverse proxy with TLS).
- **Scope:** Apple devices (iPhone/iPad via Readest) get full position sync. **Kindle is delivery-only** (stock/non-jailbroken — no position API), via Send-to-Kindle.
- **Apple file delivery:** **iCloud via `rclone`** (`iclouddrive` backend) from the Linux host.
- **Host:** the whole Dogear service (kosync + orchestrator + `rclone` + SQLite) runs on the **always-on EC2 instance** — the natural home for the public-HTTPS kosync. The **Calibre library lives on the personal MacBook** (not always-on) and is reached during send/convert passes.

> **Promise scope:** "Resume at the same place anywhere" holds for **iPhone ↔ iPad only**. The Kindle is non-jailbroken, exposes no progress API, so Dogear can deliver books to it but cannot own/track your place there — you keep your place on the Kindle manually.

> Open item to confirm: the **EPUB-everywhere** assumption in §2 (now relevant only to iPhone/iPad).

---

## 0. Prerequisite devices & their roles

| Device | Role in Dogear | Requirements / notes |
|---|---|---|
| **iPhone** | Reading device (Readest); pushes/pulls position via kosync; receives files from the shared iCloud folder | Readest installed, configured with the kosync URL + "file content"/binary matching; signed into the same Apple ID as the iPad |
| **iPad** | Same as iPhone | Same Apple ID as iPhone so the iCloud folder fans out to both |
| **Kindle** | **Delivery-only** target (no position sync — stock/non-jailbroken) | A registered Send-to-Kindle email address |
| **Always-on EC2 instance** | **Recommended host for the public-facing kosync server** (public IP + domain + auto-TLS via Caddy). Can also run the orchestrator, `rclone iclouddrive` push/delete, scheduler, and SQLite state. | Internet-reachable; the natural home for the only component that must be public |
| **Linux box (home, always-on)** | Optional. Alternative kosync host, or a place to run the orchestrator near the library. | If used as the *public* host instead of EC2, it needs port-forwarding + TLS — EC2 avoids that |
| **MacBook — personal** | Likely **Calibre library host** (source files + `calibredb`/`ebook-convert`); also the native-iCloud fallback if `rclone` proves flaky. Signed into your personal Apple ID. | Not always-on — only needs to be reachable during a send/convert pass |
| **MacBook — work** | **Out of scope.** No personal Apple ID, reading data, or Calibre library on a work machine. | — |

**Resolved allocation:**

- ✅ **Host:** whole Dogear service on the **EC2 instance** (public kosync + orchestrator + `rclone` + SQLite).
- ✅ **Calibre library:** on the **personal MacBook**.
- ✅ **`rclone` iCloud credentials:** live on **EC2**, where the orchestrator runs.

**Remaining open question (one new wrinkle from this layout):**

1. **How does the canonical EPUB get from the not-always-on MacBook to the always-on EC2?** Since Calibre lives on an intermittent MacBook but delivery runs from EC2, we need a handoff: e.g. EC2 pulls over SSH/Tailscale when the MacBook is online, the MacBook pushes on a `send` trigger, or a small sync folder. To be settled in the plan. The home **Linux box** could also act as an always-on relay/library cache here if useful.

## 1. Architecture overview

The whole Dogear service runs on the always-on **EC2 instance**. One service owns position and orchestrates file lifecycle; Calibre stays the file library on the personal MacBook; readers stay dumb clients.

```
                ┌──────────────────────────┐
                │          Calibre          │  source of truth for FILES
                │  (personal MacBook,       │  via calibredb + ebook-convert
                │   not always-on)          │
                └─────────────┬─────────────┘
                              │ export / convert → ship canonical EPUB to EC2
                              │   (when the MacBook is reachable)
                ┌─────────────▼─────────────┐
                │     DOGEAR  (EC2, always-on)│  source of truth for POSITION
                │  kosync (public HTTPS/Caddy)│◄──── progress push/pull (Apple only)
                │  orchestrator + scheduler   │
                │  rclone iclouddrive  ──────►│──── push/delete EPUBs to iCloud folder
                │  Send-to-Kindle (email) ───►│──── deliver EPUBs to Kindle (one-way)
                │  SQLite state               │
                └───────┬───────────┬─────────┘
       iCloud auto-sync │           │ Send-to-Kindle (email)
              ┌─────────▼───┐  ┌─────▼────────────────┐
              │   Readest   │  │  Kindle (stock,      │
              │ iPhone/iPad │  │  delivery-only)      │
              └─────────────┘  └──────────────────────┘
              progress ──► back to kosync       (no position sync)
```

## 2. The non-obvious linchpin: one byte-identical EPUB on the Apple devices

For kosync to recognize "the same book" across iPhone and iPad, both must read a **byte-identical file** (kosync matches by a content hash, in "binary" mode). So Dogear produces **one canonical EPUB per title** and ships that exact file to iCloud, where it fans out to both Apple devices identically. This makes **EPUB the default** for Apple delivery — one position track per title, no PDF/EPUB split. *(Assumption — flag if any title must be PDF.)*

The Kindle does **not** participate in hash matching (no position sync), so its delivered file need not be byte-identical — Send-to-Kindle re-ingests/converts it anyway.

## 3. Data flow

1. Orchestrator picks active books (within the per-device focus cap).
2. Ensures a canonical EPUB exists (convert from Calibre source if needed), computes KOReader's partial-MD5, stores `hash → book` in SQLite **before** any device syncs.
3. `rclone` pushes the EPUB into a Dogear subfolder of iCloud Drive → iCloud fans it out to iPhone/iPad → you open it in Readest. If the title is also wanted on the Kindle, Dogear emails it via Send-to-Kindle (one-way).
4. Readest (set to Dogear's kosync URL + binary matching) reports position. Dogear resolves the incoming hash → book, writes furthest position to `progress`, appends to `history`. **Kindle sends nothing back** — it has no position to report.
5. Removing/finishing a book → orchestrator deletes it from the iCloud folder. **Kindle removal is not automatable** (Send-to-Kindle is one-way; you remove it on the device/Amazon side manually).

## 4. Components (each independently testable)

- **Calibre CLI wrapper** — list/metadata/export/convert via `calibredb`/`ebook-convert`.
- **Hasher** — reimplements KOReader partial-MD5; verified against a real KOReader-synced file.
- **kosync server** — fork the Python/FastAPI `b1n4ryj4n` impl into the app, sharing SQLite; behind Caddy (auto-TLS) for public HTTPS, with register/login auth on.
- **iCloud delivery** — `rclone iclouddrive` push/delete wrapper.
- **Kindle delivery** — Send-to-Kindle email wrapper (one-way send; no removal, no position).
- **Orchestrator + scheduler** — sync passes, hash mapping, focus-cap, reward checks.
- **SQLite state** — `book / device / placement / progress / history / event / review` (per ARCHITECTURE §6).

## 5. Error handling (honest about the fragile bits)

- **rclone/iCloud auth fails** (the known beta risk) → log, retry with backoff, emit a notification; never crash the sync pass.
- **Unknown hash arrives at kosync** → store as `unmatched` and use the optional `metadata` field (filename/title/author) to resolve later, rather than dropping it.
- **Conversion fails for one book** → skip that book, log, continue.

## 6. Two risks to spike *before* committing code

1. **rclone `iclouddrive` reliability** — auth/session longevity on your account (it's beta).
2. **Deletion semantics in Readest** — does removing the iCloud file actually remove the book, or does Readest keep a sandbox copy? Plus confirm Readest honors custom kosync URL + binary matching (ARCHITECTURE cites Readest issue #1729 as yes).

## 7. Suggested phasing (Kindle is in scope but heaviest, so it comes later)

- **Phase 0 — Foundations:** Calibre wrapper, SQLite schema, partial-MD5 verified against a real file.
- **Phase 1 — Position ownership (the thesis):** kosync + Caddy public HTTPS; connect Readest; resolve hashes; store/reconcile furthest position.
- **Phase 2 — iCloud delivery:** the two spikes above, then rclone push/delete + focus-cap-through-delivery.
- **Phase 3 — Kindle (delivery-only):** Send-to-Kindle email integration (one-way send). No jailbreak, no position sync. Much lighter than the original KOReader path.
- **Phase 4 — Focus cap polish + Momentum/rewards.**
- **Phase 5 — Reviews (later).**
