# Tripshare — MVP Plan (v2, native iOS)

**Updated: 2026-12-17.** This supersedes the technical choices in the original spec. See `research-tech-decisions.md` for the reasoning behind each decision.

## What we're building

A **native iOS app** for a group trip. Everyone shoots freely; all photos land in one shared pool; **face recognition automatically gives each person the photos they appear in**; and anyone can browse the pool and grab others (scenery, group shots). **Original quality is preserved — HEIC and Live Photos intact** — so it genuinely replaces AirDrop.

- **Users:** 5 friends (all iPhone) + 1 Android, on the current trip.
- **Platform:** **iOS first** (Expo/React Native). Android is a fast-follow (stills first; Android "Motion Photos" later).
- **No startup baggage:** no SMS accounts, no payments, no B2B, no minors, no heavy legal flow.

## Locked decisions (the stack)

| Layer | Choice | Why |
|---|---|---|
| App | **Expo / React Native**, iOS-first | One codebase, native photo-library access, Live Photo support, you already have the Apple Developer account for TestFlight |
| Backend | **Cloudflare Worker** (small API) | Tiny, ~free, no servers to run |
| Photo files | **Cloudflare R2** | Cheap, **free downloads** (egress), originals stored byte-for-byte |
| Metadata | **Cloudflare D1** (SQLite) | Stores "who's in what"; instant per-person queries |
| Face recognition | **AWS Rekognition**, **EU region** (`eu-central-1`) | No gating (Azure is gated), near-free at our volume, zero ops, EU data residency |

Mixing Cloudflare (storage) + AWS (face rec) is normal and deliberate: R2's free egress wins for a download-heavy app.

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│  iPhone app (Expo)                                             │
│   join (link+name) · consent+selfie · upload · browse · save   │
└──────┬───────────────────────────────┬────────────────────────┘
       │ small API calls                │ direct file transfer
       │ (JSON)                         │ (presigned URLs)
       ▼                                ▼
┌─────────────────────────────┐   ┌───────────────────────────┐
│ Cloudflare Worker (API)     │   │ R2 bucket                 │
│  • issue presigned URLs     │   │  • HEIC still (original)  │
│  • /analyze → Rekognition   │   │  • MOV video (original)   │
│  • write tags to D1         │   │  • small JPEG (analysis)  │
│  • list photos per person   │   └───────────────────────────┘
└───┬──────────────────────┬──┘
    │                      │
    ▼                      ▼
┌──────────────┐     ┌──────────────────────────┐
│ D1 (SQLite)  │     │ Rekognition (EU)         │
│ members,     │     │ 1 collection/trip        │
│ photos, tags │     │ (face vectors only)      │
└──────────────┘     └──────────────────────────┘
```

**Key design choices:**
- The phone uploads files **directly to R2** via **presigned URLs** (time-limited passes), so the Worker never handles gigabytes and stays within its limits.
- Face detection needs JPEG/PNG; Rekognition can't read HEIC. So the phone generates a **small downscaled JPEG** of the still (e.g. max ~1920px) **only for analysis**. The stored HEIC + MOV originals are never modified.
- Face **vectors** live only in Rekognition; we never store anyone's face image.

## Data model (D1)

```sql
trips        ( id, name, start_date, end_date, invite_code, created_at )
members      ( id, trip_id, name, face_id, device_token, consented_at )
photos       ( id, trip_id, uploaded_by, r2_key_heic, r2_key_mov,
               r2_key_jpeg, taken_at, width, height, is_live, created_at )
photo_people ( photo_id, member_id, confidence )   -- the "who's in it" tags
removals     ( photo_id, member_id )                -- "that's not me" overrides
```

"My photos" = `photos` joined to `photo_people` where `member_id = me` and not in `removals`.
"All / Shared" = every photo in the trip.

## The upload + Live Photo pipeline (the special sauce)

1. User picks photos from the library (`expo-image-picker` / `expo-media-library`, `expo-live-photo`).
2. For each item the app reads the **original HEIC still**, and if it's a Live Photo, the **paired MOV** + the shared **content-identifier UUID**.
3. App makes a **small JPEG** of the still for analysis.
4. App asks the Worker for presigned URLs and **PUTs the HEIC, the MOV, and the small JPEG straight to R2**.
5. App calls the Worker `/analyze`; the Worker reads the small JPEG and runs face recognition (below), writing tags to D1.
6. On **download**, the app pulls the HEIC + MOV, writes the shared UUID into both, and registers them as **one asset** via Apple's `PHAssetCreationRequest` (`.photo` + `.pairedVideo`) → lands in Photos as a real, playable Live Photo, same as AirDrop.

## Face-recognition flow (Rekognition)

- **One collection per trip** (holds only the 5 enrolled face vectors).
- **Enroll (once per person):** selfie → `IndexFaces` into the collection with `ExternalImageId = member_id`; store the returned `FaceId` on the member.
- **Per uploaded photo:** index all faces in the analysis JPEG, then `SearchFaces` each against the collection with a **match threshold ~92%**; every match above threshold becomes a `photo_people` tag; clean up any transient indexed faces so the collection stays = 5 people. *(Multi-face handling is the one non-trivial bit to validate early — see risks.)*
- **Correction:** a **"remove me / that's not me"** button writes to `removals` so a wrong tag disappears from that person's tab. (The original spec cut this; we're keeping it — face rec will occasionally misfire.)

## Screens (trimmed from 14 → ~8)

1. **Join** — open invite link, enter your name
2. **Consent + selfie** — "Allow face recognition?" + take 1–2 selfies
3. **Trips list** — your trips, "create trip"
4. **Create trip** — name, dates, shareable invite link
5. **Upload picker** — pick photos (optionally filtered to trip dates), confirm
6. **My photos** — photos you're in; select / select-all / download; "remove me"
7. **All / Shared** — everything; select / download
8. **Photo viewer** — full-screen, Live Photo plays, download

Cut: separate gallery-permission screen (handled inline), in-app camera, participants-management screen (minimal), payment screen, settings beyond consent toggle + delete.

## Scope: in / out

**In (v1):** join by link + name · consent + selfie enrollment · upload originals (HEIC + Live Photo) · auto-sort via Rekognition · My/All tabs · **manual "remove me"** · select + download (Live Photo reconstructed) · end-of-trip delete · TestFlight distribution to the 5.

**Out (for now):** SMS auth · payments/pricing/B2B · 60-day auto-delete + reminders (manual delete only for v1) · Android (fast-follow) · editing/filters/albums/search · chat/likes/comments · minors.

## Privacy (5 consenting adults)

- One-time **"I agree to face recognition"** tap before any selfie; can be revoked in settings (deletes your face vector).
- Face vectors stored in **EU region**, used **only** to sort this trip's photos.
- **Delete** the Rekognition collection + all R2 files at trip end (manual button in v1).
- **Adults only.**

## Costs (whole trip)

| Item | Trip cost |
|---|---|
| Apple Developer | already paid ($99/yr) |
| R2 storage (~60–100 GB incl. Live Photo MOVs) | ~**$1–1.5 / month** |
| Downloads (R2 egress) | **$0** |
| Rekognition (enroll + ~4–5k photos, one-time) | ~**$10–15** |
| Worker + D1 + domain | **$0** (free tiers) |
| **Total extra for the trip** | **≈ $12–17** |

## Build plan (phased, so it's usable on the trip)

| Phase | What | Rough size |
|---|---|---|
| **0. Foundations** | AWS acct + Rekognition (EU) · Cloudflare R2 bucket + D1 + Worker scaffold · Expo project · TestFlight pipeline (EAS) | S–M |
| **1. Backend skeleton** | Worker endpoints (create trip, join, presigned URLs, analyze, list) + D1 schema | M |
| **2. App skeleton** | Expo app, navigation, join-by-link + name, trips list, create trip | M |
| **3. Upload pipeline** | pick from library, read HEIC + MOV + make analysis JPEG, PUT to R2 | M–L |
| **4. Face recognition** | selfie enrollment + per-photo detect/search + tags to D1 + threshold | M |
| **5. Browse + download** | My/All tabs, viewer, select/select-all, **Live Photo reconstruction on save** | M–L |
| **6. Consent + correction + cleanup** | consent screen, "remove me", end-of-trip delete | S–M |
| **7. Ship to friends** | TestFlight build, invite the 5, dogfood on the trip | S |
| **(8. Android fast-follow)** | stills on Android; Motion Photos later | later |

**Suggested first slice to prove it end-to-end** (thin vertical): create trip → join → upload one Live Photo → it stores originals → enroll selfie → photo auto-tags to the right person → download reconstructs a playable Live Photo. Once that single path works, the rest is breadth.

## Open questions / risks to watch

- **Multi-face detection** in Rekognition (group photos) — validate the index→search→cleanup approach early; it's the one fiddly part.
- **Live Photo reconstruction on save** — confirm `expo-live-photo` / a small custom native module reliably re-pairs via `PHAssetCreationRequest`; test on a real device both ways.
- **Face-rec accuracy at night / distance / sunglasses** — the "remove me" button is the safety net; set the match threshold conservatively (~92%).
- **The one Android friend** — briefly a gap in v1; decide whether they wait for the fast-follow or get a stills-only path.
- **Rekognition exact 2026 EU pricing** — confirm on the live pricing page (cost is small regardless).

---

*Next step: on approval, start at Phase 0 and build the thin vertical slice first.*
