# Tripshare — Technical Research & Recommendations

**Scope of this doc:** the real near-term goal — a working app for **5 adult friends on the current trip** — not the full startup pilot. Date: 2026-12-17.

**The problem we're solving (confirmed):** 5 people each shoot lots of photos. Today each person must scan their own roll, work out who's in each photo, and send each friend their pictures. The hard part is the *sending/distribution*; the *who's-in-it* is easy for a human but tedious at volume. Both must disappear. Target experience: everyone shoots freely → all photos land in one pool → **the app automatically gives each person the photos they appear in** → and anyone can also browse the pool and pick others (scenery, group shots).

**Consequence:** face recognition (auto-routing each photo to the people in it) is the **core engine**, not an optional extra. The research below is about building *just enough* of it, cheaply and fast.

---

## 1. Build target: native app vs. web (PWA) — the key fork

This is the decision that matters most, because of how phones expose photos to apps.

**Finding:** A web app / PWA **cannot reliably get the original file** on iPhone. When a user picks from the Photo Library through a web file input, iOS Safari typically hands the page a **JPEG transcode**, not the original HEIC, and the **Live Photo** (the paired short video) is **not exposed to the web at all**. It also can't read the whole library to auto-upload by date — the user must manually multi-select. (Sources below.)

**A native app (Expo / React Native)** *can* get the originals: `expo-image-picker` / `expo-media-library` return the **original asset including HEIC** when you skip compression (with photo-library permission), and can access the full library.

So the two realistic paths:

| | **PWA (web app)** | **Native app (Expo)** |
|---|---|---|
| Install | None — open a link, "Add to Home Screen" | Install via TestFlight / dev build |
| Quality | **Full resolution, but JPEG** (HEIC transcoded by iOS). Still *far* better than WhatsApp (WhatsApp downscales to ~1600px + heavy recompress). | **True originals** — HEIC, full quality |
| Live Photos | ❌ Not possible on web | ✅ Preserved |
| Auto-upload by trip dates | ❌ Manual multi-select only | ✅ Can read library and filter by date |
| Build effort / time-to-use | **Lowest** — usable within days | Higher — needs Apple Developer account ($99/yr) to distribute via TestFlight, plus EAS builds |
| Cost | ~free | +$99/yr Apple account |
| Face recognition | ✅ Works (runs server-side on uploaded photos) | ✅ Works |

**Recommendation for *this trip*:** start with the **PWA**. Full-resolution JPEG is a massive upgrade over WhatsApp and solves the quality pain for viewing/printing; face recognition works identically. You lose Live Photos and true-original HEIC — accept that for v1. If, after using it, Live Photos / true originals matter enough, graduate to the Expo native app (the backend and face-rec stay the same; only the client changes).

---

## 2. Face recognition: how to run it

### Options surveyed

- **Azure Face API — ruled out.** Face *identification* is **gated**: new customers must apply and be approved before use. Not viable for a quick MVP.
- **AWS Rekognition — recommended.** No gating for the face-collection APIs, pay-per-use, near-free at our volume, zero servers to run. Store data in an **EU region** (e.g. Frankfurt `eu-central-1`) for data residency.
- **Self-hosted (CompreFace / InsightFace) — overkill here.** The software is free and accurate (InsightFace ~99.86% LFW, CompreFace wraps it in a Docker REST API), and it keeps face data on your own box. But user reports put real resource needs at **~4 cores and 6–12 GB RAM**, i.e. a ~$20–40/month VPS plus ops work — *more* cost and hassle than Rekognition for 5 people. Only worth it if "no face data leaves our server" is a hard requirement.

### How the matching actually works (Rekognition)

1. **One collection per trip** (a set of stored face vectors — not images).
2. **Enrollment:** each of the 5 takes one selfie → `IndexFaces` adds their face vector to the collection, tagged with their name. One-time.
3. **Per uploaded photo:** a photo can have several people, and `SearchFacesByImage` only looks at the *largest* face. So the correct multi-face pattern is: `IndexFaces` on the uploaded photo (indexes **all** faces in it) → for each returned face, `SearchFaces` against the trip collection → each match tells us "person X is in this photo." Write those tags to the DB.
4. **Browse:** "My photos" = photos tagged with me; "All/Shared" = everything.
5. **Teardown:** delete the collection + the R2 objects at the end of the trip.

**Important gap to fix even in v1:** add a manual **"remove me / that's not me"** control. Face rec *will* make mistakes (sunglasses, hats, night, distance), and without a correction button every error is permanent and visible. The original spec cut this; don't.

---

## 3. Storage

**Cloudflare R2** — object storage for the photo files.

- **$0.015 / GB-month**, **no egress fees** (downloads are free — important, since everyone downloads a lot), **10 GB-month free tier**.
- Class A ops (uploads) $4.50/million, Class B (reads) $0.36/million, both with generous free tiers (1M / 10M per month).

Photo *files* live in R2. A small **metadata DB** (Cloudflare **D1**/SQLite, or Supabase Postgres) holds: members, photos, and the per-photo "who's in it" tags. Face **vectors** live only inside the Rekognition collection.

---

## 4. Proposed architecture (lean)

```
 [ Phone: PWA ]
   • join via trip link + enter name
   • one-time selfie  ─────────────►  enroll face (IndexFaces → collection)
   • pick & upload photos ──────────►  upload to R2 (presigned URL)
   • browse "My photos" / "All" ◄────  read tags from DB
   • select + download originals ◄───  from R2 (free egress)

 [ Backend: Cloudflare Worker ]  (tiny API)
   • hands out upload/download URLs
   • on each new photo: IndexFaces(photo) → SearchFaces per face
                        → write {photo, person} tags to D1
   • lists galleries per person

 [ Stores ]
   • R2 bucket          → photo files
   • D1 (SQLite)        → members, photos, tags
   • Rekognition (EU)   → face vectors (one collection per trip)
```

Auth for 5 friends = a **shared trip link + a code** and "enter your name." No SMS, no accounts, no password recovery.

---

## 5. Costs for the trip

Assume ~5 people, a 1–2 week trip, roughly **3,000–5,000 photos total**, ~**40 GB**.

| Item | How it's charged | Trip cost |
|---|---|---|
| **R2 storage** | $0.015/GB-mo, 10 GB free, egress free | **~$0.50 / month** (≈ free for a short trip) |
| **Downloads** | R2 egress free | **$0** |
| **Rekognition** | enroll 5 selfies (free tier); `IndexFaces` ~$1/1,000 photos; `SearchFaces` ~$1/1,000 faces; 1,000 images/mo free | **~$8–15 one-time** for the whole trip |
| **Compute (Worker)** | free tier (100k req/day) | **$0** |
| **Domain** | `*.workers.dev` subdomain | **$0** |
| **Apple Developer** | only if you go **native** | **$0 (PWA)** / $99/yr (native) |
| **Total — PWA path** | | **≈ $10–15 total for the trip** |

Essentially the cost is the one-time Rekognition pass; everything else rounds to free. (Self-hosting face-rec instead would *add* ~$20–40/mo for a server — not worth it here.)

---

## 6. Privacy / legal (5 consenting adults)

Face vectors are "sensitive biometric data" under Israel's Amendment 13 and GDPR. For **private, personal use among 5 consenting adults** the risk is low, but good hygiene:

- A clear one-time **"I agree to face recognition"** tap before any selfie.
- Store face vectors in an **EU region**; don't use them for anything but sorting this trip's photos.
- **Delete** the collection and all photos at the end of the trip.
- **Adults only** — no minors (that's what makes the school/Poland markets a legal minefield; keep them out entirely for now).

This is light because it's not a commercial product. The heavy legal machinery in the spec is for the startup, not for your trip.

---

## 7. Recommended MVP scope (final cut)

**Build:**
- Join by link + name (no SMS/accounts)
- One-time consent + selfie enrollment
- Upload photos (full-res) to the shared pool
- Auto-sort via Rekognition → "My photos" + "All" tabs
- **Manual "remove me" correction**
- Select / "select all" + download to gallery
- Simple end-of-trip delete

**Cut for now:** SMS auth, payment/pricing/B2B, 60-day auto-delete + reminders, in-app camera, native dual-platform (start PWA), Live Photos (web limitation), minors/schools, legal consent machinery beyond the simple tap.

---

## 8. Open technical risks / to verify

- **Exact Rekognition 2026 per-1,000 rate** — confirm on the live pricing page for the EU region (figures here are from the tier table and are ~correct but not pinned to a 2026 snapshot).
- **HEIC on the PWA** — behavior varies by iOS version / installed-PWA vs browser. Accept both HEIC and JPEG and **convert server-side**; test on a real iPhone both ways.
- **Multi-face accuracy** at distance / night — the "remove me" button is the safety net.
- **Rekognition region & SearchFaces billing** — verify `SearchFaces`-by-id is billed as expected at volume (negligible here regardless).

---

## Sources

- AWS Rekognition pricing — https://aws.amazon.com/rekognition/pricing/
- Rekognition storage vs non-storage ops — https://docs.aws.amazon.com/rekognition/latest/dg/how-it-works-storage-non-storage.html
- Rekognition 2021 price cut (tier rates) — https://aws.amazon.com/about-aws/whats-new/2021/11/amazon-rekognition-pricing-apis/
- IndexFaces API — https://docs.aws.amazon.com/rekognition/latest/APIReference/API_IndexFaces.html
- Cloudflare R2 pricing — https://developers.cloudflare.com/r2/pricing/
- Azure Face API responsible-AI gating — https://azure.microsoft.com/blog/responsible-ai-investments-and-safeguards-for-facial-recognition/
- Azure Face API pricing — https://azure.microsoft.com/en-us/pricing/details/cognitive-services/face-api/
- Expo ImagePicker (returns original incl. HEIC) — https://docs.expo.dev/versions/latest/sdk/imagepicker/
- Expo MediaLibrary — https://docs.expo.dev/versions/latest/sdk/media-library/
- Handling HEIC uploads from iPhones in 2026 — https://dev.to/heicnow/handling-heic-uploads-from-iphones-in-2026-what-breaks-and-how-to-fix-it-58a2
- CompreFace (self-hosted face recognition) — https://github.com/exadel-inc/CompreFace

---

## ADDENDUM (2026-12-17): Live Photos & HEIC — can we match AirDrop? → recommendation changed to NATIVE

**Why this matters:** the main reasons people AirDrop are (1) Live Photos and (2) true original quality. These are precisely what a web app cannot deliver, so the earlier "start with PWA" recommendation is **superseded** — build **native (Expo), iOS-first**.

### How a Live Photo is actually stored
A Live Photo is **two files linked by a UUID**, not one format:
- a **HEIC still** — UUID lives in Apple "MakerApple" metadata (key 17 / tag 0x0011)
- a **MOV video** — UUID lives in `com.apple.quicktime.content.identifier`

Photos merges them into one playable Live Photo **only if the UUIDs match**. AirDrop copies both files + metadata intact (so it re-pairs); social apps re-encode and drop the video/UUID (so the motion dies). To transfer one faithfully you must carry **both files + the shared UUID**, then reconstruct the asset.

### Why web (PWA) structurally can't do it
- The browser file picker hands the page **only the still** (usually transcoded to JPEG). There is **no web API** to extract the paired MOV or the UUID from the user's library.
- Apple's **LivePhotosKit JS** only *plays* a Live Photo already on a server — it cannot *capture* one from the phone.
- The block is on **both ends**: web can't upload a Live Photo and can't save one back as playable (reconstruction needs native code).
- Conclusion: **a PWA cannot replace AirDrop for Live Photos / true originals.**

### How native does it (the pipeline)
1. **Upload:** `expo-image-picker` / `expo-media-library` (+ `expo-live-photo`) read the **original HEIC still + MOV + UUID**, unaltered.
2. **Store:** both files go to R2 **byte-for-byte** — true original quality preserved.
3. **Face recognition:** Rekognition accepts only JPEG/PNG, so the server makes a **throwaway JPEG copy of the still** for detection; the stored original is never modified.
4. **Download/save:** the app writes the shared UUID into both files and registers them as one asset via Apple's **`PHAssetCreationRequest`** with the **`.pairedVideo`** resource → lands in Photos as a real, playable Live Photo (same result as AirDrop).

### Cost / complexity of going native
- **Apple Developer account: $99/yr** (to distribute to the 5 friends via TestFlight).
- **Engineering:** Live Photo reconstruction needs a small **custom native module**; the hard parts are solved by open-source tools (`makelive`, `livephotopairer`, `expo-live-photo`). A few extra days vs a PWA.
- **Storage:** MOVs roughly **double** the data → ~60–100 GB for the trip → still ~**$1–1.5/month** on R2.
- **Android:** uses a different "Motion Photo" format; do **iOS first**, React Native still covers Android stills later.
- Face-rec cost (~$10–15 one-time) and free R2 egress are unchanged.

### Revised recommendation
**Native (Expo), iOS-first.** It's the only path that beats AirDrop on Live Photos + originals, which is the whole point. The PWA is cheaper/faster but cannot meet the core requirement, so it's a false economy.

### Additional sources (Live Photo research)
- Apple — Capturing and saving Live Photos (`PHAssetCreationRequest`, paired video) — https://developer.apple.com/documentation/avfoundation/capturing-and-saving-live-photos
- Expo Live Photo SDK — https://docs.expo.dev/versions/latest/sdk/live-photo/
- Apple LivePhotosKit JS (playback only) — https://developer.apple.com/documentation/livephotoskitjs
- What iOS needs to treat a video as a Live Photo (UUID mechanism) — https://dev.to/ethan_brooks/what-ios-actually-needs-to-treat-a-video-as-a-live-photo-1ai3
- makelive (pair HEIC + MOV into a Live Photo) — https://github.com/akvaithi/makelive
- livephotopairer — https://github.com/dotfrankruan/livephotopairer
