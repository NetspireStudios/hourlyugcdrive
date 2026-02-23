# HourlyUGC — Video Drive Plan

Creators make videos. Brands receive them. Everything stays on hourlyugc.com.
No Google Drive. No Dropbox. No WeTransfer links.

We use **Cloudflare R2** to store videos and **Cloudflare Stream** to let people
watch them. A **credit system** controls who can download the originals.

---

## The People

- **Creator** — Makes videos. Uploads them. Paid by the hour.
- **Editor** — Part of the internal team. Watches and downloads videos to edit them.
- **Brand** — The paying customer. Watches previews, then spends credits to download originals.

---

## Step 1 — Creator uploads a video

1. Creator clicks "Upload" on the site.
2. The site asks the backend for a temporary upload link.
3. The backend creates a link that points directly to Cloudflare R2.
4. The video uploads straight from the creator's browser to R2.
5. The backend saves the video info (name, size, who uploaded it) to the database.

**What happens here:**
- The video file never goes through our server — it goes straight to Cloudflare.
- The original quality is kept exactly as-is. No compression. No conversion.
- Even if 100 creators upload at the same time, the server stays fast.

---

## Step 2 — A watchable preview is created automatically

1. Right after the upload finishes, the backend tells Cloudflare Stream about the new video.
2. Stream grabs the video from R2 and creates multiple versions (360p, 720p, 1080p).
3. Stream sends back a Video ID. The backend saves it to the database.
4. The video status changes from "processing" to "ready."

**What happens here:**
- Nobody has to download a 1 GB file just to watch it.
- The preview adjusts quality based on the viewer's internet speed.
- This is all automatic — no one has to press a button.

---

## Step 3 — Editor watches and reviews the video

1. Editor logs in and opens the video dashboard.
2. They click a video — it plays instantly inside the site using the Cloudflare Stream player.
3. If the video looks good, they move on.
4. If they need the raw file to edit it, they click "Download Original."
5. The backend checks that they're an Editor (internal team) and gives them a free download link.
6. If they edit the video, they re-upload the polished version through the same upload flow.

**What happens here:**
- Editors can watch everything without downloading anything.
- Editors don't spend credits — they're on the team.
- Re-uploaded edits get linked to the original video.

---

## Step 4 — Brand watches the preview

1. Brand logs in and sees the videos assigned to them.
2. They click a video — it plays instantly inside the site.
3. The quality adjusts to their internet speed (fast connection = 1080p, slow = 480p).
4. They can watch as many times as they want. No credits spent for watching.

**What happens here:**
- Brands see a polished video player on hourlyugc.com. No external links.
- Previewing is almost free for us (fractions of a cent per view).
- Brands can share the preview with their team before deciding to download.

---

## Step 5 — Brand downloads the original (credits are spent here)

1. Brand clicks "Download Original."
2. The backend checks the database: does this brand have enough credits?
3. **If yes:**
   - Deduct 1 credit from their balance.
   - Log the transaction (which video, when, how many credits).
   - Create a temporary download link from R2 (expires in 1 hour).
   - The brand's browser downloads the file directly from Cloudflare.
   - They receive the exact original file — zero quality loss.
4. **If no:**
   - Show a message: "You need more credits."
   - Send them to the top-up / purchase page.

**What happens here:**
- This is the only step that costs credits.
- The download goes directly from Cloudflare to the brand. Our server doesn't touch it.
- The download link expires after 1 hour so it can't be shared around.
- It costs us $0 in download fees (Cloudflare R2 has zero egress charges).

---

## The Credit System (CONCEPT — Not Final)

The exact pricing, tiers, and numbers below are working examples.
They will be finalized by the team before launch.

### How it works

Credits are the currency inside HourlyUGC. Brands spend credits to download
original video files. Previews are free and unlimited — that's the hook.

### GB-based model

Credits are based on **how many gigabytes** the brand downloads.
1 credit = 1 GB. A 500 MB video costs 0.5 credits. A 2 GB video costs 2 credits.
This means brands pay proportionally to what they actually use.

### Example pricing tiers (concept only)

| Tier                  | Credits (GB) | Price   | Per GB  | Savings |
|-----------------------|-------------|---------|---------|---------|
| Pay-as-you-go         | 1 GB        | $3.00   | $3.00   | —       |
| Starter Pack          | 10 GB       | $25.00  | $2.50   | 17% off |
| Growth Pack           | 50 GB       | $99.00  | $1.98   | 34% off |
| Scale Pack            | 200 GB      | $299.00 | $1.50   | 50% off |

### Why this approach works

- Free previews are the hook. Brands watch unlimited, get invested.
- Credits create urgency. Limited resource, encourages commitment.
- Volume discounts reward loyalty. Bigger packs = cheaper per GB.
- Our actual cost per GB downloaded is $0 (R2 egress is free).
  At $1.98/GB, credits are nearly pure margin.

### Who spends credits?

| Role     | Spends credits? | Why                                         |
|----------|-----------------|---------------------------------------------|
| Creator  | No              | They upload. They don't download.            |
| Editor   | No (or maybe)   | Internal team. Free downloads or shared pool. |
| Brand    | Yes             | They spend credits based on download size.   |

---

## Verified Cost Breakdown (1,000 videos per day)

All prices verified from official Cloudflare pricing pages (Feb 2026).

**Assumptions:**
- 1,000 videos uploaded per day (30,000/month)
- Average file size: 500 MB
- New storage per month: ~15 TB
- Average video length: ~1 minute (typical UGC)
- Each video previewed ~3 times (editor + brand + brand team)
- Each video downloaded once by a brand

### Month 1 (15 TB stored)

| Item                              | Calculation                                       | Cost      |
|-----------------------------------|---------------------------------------------------|-----------|
| R2 Storage (~7.75 TB avg)         | 7,750 GB × $0.015                                | $116.25   |
| R2 Operations (uploads/downloads) | 30K writes + 30K reads — within free tier          | $0.00     |
| R2 Egress (brand downloads 15 TB) | **Free — always $0**                              | **$0.00** |
| Stream Storage (30,000 min)       | 30,000 ÷ 1,000 × $5                              | $150.00   |
| Stream Delivery (90,000 min)      | 90,000 ÷ 1,000 × $1                              | $90.00    |
| **Total**                         |                                                   | **~$356** |

### Month 6 (90 TB stored)

| Item                  | Cost      |
|-----------------------|-----------|
| R2 Storage (90 TB)    | $1,350.00 |
| R2 Egress             | $0.00     |
| Stream Storage        | $900.00   |
| Stream Delivery       | $90.00    |
| **Total**             | **~$2,340** |

### Month 12 (180 TB stored)

| Item                  | Cost       |
|-----------------------|------------|
| R2 Storage (180 TB)   | $2,700.00  |
| R2 Egress             | $0.00      |
| Stream Storage        | $1,800.00  |
| Stream Delivery       | $90.00     |
| **Total**             | **~$4,590** |

### If we used Google Cloud Storage instead (Month 1)

| Item                                  | Cost       |
|---------------------------------------|------------|
| GCS Storage (~7.75 TB avg)            | $155.00    |
| GCS Egress — downloads (15 TB)        | $1,750.00  |
| GCS Transcoder API (30,000 min)       | $450.00    |
| GCS Egress — preview streams          | $1,080.00  |
| **Total**                             | **~$3,435** |

**Cloudflare: ~$356/month vs Google: ~$3,435/month — that's 90% cheaper.**

### 12-month total spend

| Platform                  | Year 1 Total |
|---------------------------|-------------|
| Cloudflare R2 + Stream    | ~$30,330    |
| Google Cloud Storage       | ~$62,760    |
| **Savings**               | **$32,430** |

---

## Why this is fast

- **Uploads skip the server.** File goes straight from browser to Cloudflare.
- **Previews are instant.** No one downloads a huge file just to watch.
- **Downloads skip the server too.** Brand pulls directly from Cloudflare.
- **Quality is never touched.** R2 stores the exact original file.
- **Everything is on hourlyugc.com.** No external links.

---

## What we need to build

1. Create a Cloudflare account and turn on R2 + Stream.
2. Create an R2 bucket (the folder where all videos go).
3. Build a function that creates temporary upload links for creators.
4. Build a function that sends new uploads to Stream for preview generation.
5. Build a function that checks credits and creates temporary download links.
6. Build a function that handles credit purchases (Stripe → add credits to the database).
7. Update the upload page to send files directly to R2 with a progress bar.
8. Add the Cloudflare Stream video player to the dashboard.
9. Add a "Download Original" button that checks credits first.
10. Set up database security so brands can't edit their own credit balance.
