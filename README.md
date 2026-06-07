# Dogear

**Pick up where you left off — on whatever device is in your hand.**

Dogear keeps your *active* reads and your *reading progress* in sync across Calibre, your iPhone/iPad, and Kindle. It is not a library manager. It is the thin layer that puts the right book on the right device, **owns and keeps your place**, and — gently — helps you stay focused on finishing what you started.

---

## Why Dogear exists

Modern reading is fragmented across ecosystems that were never designed to talk to each other:

- **Calibre** is where many readers keep and organize their files (Windows, macOS).
- **Your iPhone and iPad** are where you read on the couch — through a reader that lets your progress out (more on that below), not Apple Books, which locks your position behind iCloud where nothing else can reach it.
- **Kindle** is where they read in bed or in the sun.

Each of these is a walled garden. Moving a single book between them is a manual chore — export, convert, email-to-Kindle, side-load to your phone, re-find your page. And the thing readers care about most, *where they stopped*, doesn't travel at all. You finish a chapter on the iPad, pick up the Kindle, and you're hunting for your place.

The result is friction at exactly the moment that should be frictionless: the moment you want to keep reading.

**Dogear removes that friction.** It treats "what I'm reading right now" and "how far I've gotten" as the two things worth syncing — and quietly handles the file format and progress translation between ecosystems so the reader never has to think about it.

The name says it: a dog-eared page is the oldest, simplest bookmark there is. Dogear is that bookmark, made portable across every device you own.

---

## What Dogear is

A lightweight sync tool with a clear, narrow job:

1. **Put the right book on the right device.** Not every book belongs on every device — that's a choice, and it depends on the book and where you want to read it. Dogear handles the *lifecycle*: send a book to a device when you want it there (in the right format — `.epub` for an open reader like Readest on iPhone/iPad, `.azw3`/`.mobi`/Send-to-Kindle for Kindle), and remove it when you're done. Devices stay lean and intentional, not cluttered with everything you own.
2. **Own your reading position — Dogear is the source of truth.** Dogear runs the sync server that both your iPhone/iPad reader and your Kindle talk to, so your furthest position and reading history live in one place that *Dogear controls*. Stop on one device, resume on another at the exact same spot. This is not a hopeful sync against a closed app you can't reach into — the canonical record is yours, the protocol is open, and Dogear is accountable for keeping it correct in both directions. (The one deliberate exception is dropping Apple Books, whose progress Apple keeps locked away; Dogear reads on iPhone/iPad through a reader that exposes position over an open protocol instead.)
3. **Keep you focused.** Each device has a cap on how many books can be *in progress* at once (you set it). The goal is to protect attention, not to maximize how much is loaded. More on this below.
4. **Stay out of the way.** Run it on a schedule or on demand. No new app to live in, no new place to "manage" your reading.

Think of it as a **ferry for the books you're actually reading** — and a quiet coach that keeps you from over-loading your plate — not a warehouse for everything you own.

---

## What Dogear is *not* (non-goals)

Scope discipline is the whole point of this product. Dogear deliberately does **not**:

- **Store or back up your full collection.** That's Calibre's job, and Calibre is excellent at it. Dogear assumes you already have a library somewhere; it only cares about the handful of books in active rotation.
- **Replace any reading app.** You keep reading in Readest (or another open reader) on iPhone/iPad and on your Kindle. Dogear has no reader of its own and no ambition to build one — it only needs the reader to expose your position over an open protocol.
- **Become a cloud service or social platform.** No accounts to sell, no feeds, no "readers also enjoyed." It's a personal utility that runs on your machines and moves your files.
- **Manage metadata, tags, or organization.** Curation lives in Calibre. Dogear touches a book only to deliver it and to remember your place.

If a feature makes Dogear more of a *library*, it's probably out of scope. If it makes Dogear better at *keeping you reading on the go*, it's probably in.

---

## Focus & momentum

Dogear has a gentle opinion: **reading is better when you're not spread thin.** A few small mechanics encode that.

- **A cap on books in progress, per device.** You decide the number. Once a device hits its limit, Dogear won't pile on another active book until you finish or set one aside. The point isn't restriction for its own sake — it's protecting your attention so the books you start actually get read.
- **Reward every little win.** Finishing a book, hitting a streak, closing out a long-neglected read, clearing a device back down to focus — these get acknowledged. Small, genuine, frequent. Momentum compounds when progress feels good.
- **No punishment, ever.** Setting a book aside is not a failure. There are no guilt nudges, no "you abandoned 7 books" shaming, no broken-streak penalties. Dogear celebrates what you do read and stays silent about what you don't. Reading should never feel like a chore you're behind on.
- **Ask for reviews — later, and lightly.** After you finish a book, Dogear may invite a quick review or rating to close the loop and build your personal reading history. This is opt-in, never blocking, and explicitly a *later* feature — the core sync and focus mechanics come first.

The throughline: **encourage, never coerce.** Dogear is a supportive companion to your reading, not a productivity taskmaster.

---

## Who it's for

The reader who:

- Owns books across **more than one ecosystem** and refuses to pick just one device.
- Already trusts **Calibre as the source of truth** for their files.
- Reads the same book in **multiple places** (commute, couch, bed, travel) and is tired of losing their place — or tired of the manual export/convert/send dance.
- Wants a tool they can **set up once and forget**, not another app to tend.

This is a personal, self-hosted utility for hands-on readers — not a mass-market consumer product.

---

## How it fits together (at a glance)

```
        ┌─────────────┐
        │   Calibre   │   ← source of truth for FILES
        │ Win 11/macOS│
        └──────┬──────┘
               │
          ┌────▼────┐
          │ Dogear  │   ← source of truth for POSITION
          └────┬────┘      (runs the sync server both readers talk to);
       ┌───────┴────────┐   sends/removes books, enforces the focus cap
       ▼ ▲            ▼ ▲
┌────────────┐   ┌────────────┐
│   Readest  │   │   Kindle   │
│ iPhone/iPad│   │ (KOReader) │
└────────────┘   └────────────┘
```

Dogear sits between your library and your readers: Calibre owns the *files*, Dogear owns the *reading position*. Because both readers speak the same open sync protocol to a server Dogear runs, your place flows correctly in both directions — no closed ecosystem in the loop to lose it.

---

## Guiding principles

- **One job, done well.** Availability, continuity, and focus. Everything else is someone else's job.
- **Respect the source of truth.** Calibre owns the library; Dogear never fights it for ownership.
- **Own the reading position.** Dogear runs the sync server and holds the canonical record of where you are. It never guesses, never corrupts your place, and never depends on a closed app to hand it back.
- **Encourage, never coerce.** Reward progress, stay silent on setbacks. No guilt, no punishment, no pressure.
- **Invisible when it's working.** The best outcome is that you never think about Dogear — you just always have your book, on your page.
- **Your files, your machines.** No lock-in, no mandatory cloud, no hostage-taking of your reading data.

---

## What success looks like

You finish a chapter on your iPad at lunch. That evening you pick up your Kindle, open the same book, and it's already there — on the right page. You never opened Dogear. You never converted a file. You just kept reading.

That moment is the entire product.
