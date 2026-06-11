# ig-ingest-test — Terms & Privacy Policy Page Design

**Date:** 2026-06-10  
**Repo:** muribe0/ig-privacy  
**Published at:** https://muribe0.github.io/ig-privacy/

---

## Goal

Create and publish a single combined Privacy Policy + Terms of Service page required by the Meta Developer Portal for the `ig-ingest-test` app. The app is a read-only Instagram data testing tool used exclusively by users with the Instagram Tester role.

---

## Architecture

Single static file: `index.html` at the repo root, published via GitHub Pages (main branch, root folder). No build step, no dependencies, no framework. Inline CSS for styling.

**URL structure:**
- `https://muribe0.github.io/ig-privacy/` — root loads index.html
- `#privacy` anchor — jumps to Privacy Policy section
- `#terms` anchor — jumps to Terms of Service section

Both anchor URLs can be pasted directly into the Meta App Dashboard privacy/terms fields.

---

## Instagram API: Login Type

**Instagram Login** (not Facebook Login).

The app only accesses Instagram data. Instagram Login avoids the requirement to connect a Facebook Page, keeps the OAuth flow simple, and is the correct product for IG-only apps.

---

## Instagram API: Permissions

| Permission | Scope | What it provides |
|---|---|---|
| `instagram_business_basic` | Profile + Media + Tags | User profile info (name, bio, profile picture, follower count), user's own posts/reels/stories (caption, media type, timestamp, permalink), and tagged media via `/me/tags` (posts/photos where the user is @mentioned) |
| `instagram_business_manage_comments` | Comments | Read access to all comments on the user's own media, including comments that @mention the user |

**No other permissions are requested.** Specifically excluded: `instagram_business_content_publish`, `instagram_business_manage_messages`, `instagram_business_manage_insights`.

All access is read-only. The app never writes, publishes, or modifies any Instagram content.

---

## Page Content

### Privacy Policy

- **Data accessed:** Instagram profile info, posts, comments, and @mentions, fetched via the Instagram Graph API using the permissions above.
- **Purpose:** Developer testing only. The app is in development mode and accessible only to authorized Instagram Testers.
- **Storage:** None. Data is fetched transiently for testing purposes and immediately discarded. No database, no logs, no persistent storage of any kind.
- **Analysis:** None. No conclusions, inferences, scores, or summaries are derived from the data.
- **Publishing:** None. Fetched data is never displayed publicly, shared, or redistributed.
- **Third parties:** Data is not shared with any third party.
- **Commercial use:** None.
- **Contact:** mauriciouriberollano@gmail.com

### Terms of Service

- **What the app is:** `ig-ingest-test` is a Meta developer testing tool that reads Instagram data via the Instagram Graph API.
- **Authorized users:** Only users explicitly added as Instagram Testers in the Meta Developer Portal.
- **Permitted use:** Read-only API testing within the Meta development environment.
- **Prohibited uses:** Redistribution of any fetched data; commercial use; use outside the authorized tester context; automated scraping beyond the scope of API testing.
- **Disclaimer:** The app is provided as-is for testing purposes. No warranties of any kind. The developer is not liable for any issues arising from use.

---

## Publishing

1. Create `index.html` at repo root with both sections.
2. Push to `main` branch on `muribe0/ig-privacy`.
3. Enable GitHub Pages in repo Settings → Pages → Source: main branch, root (`/`).
4. Page goes live at `https://muribe0.github.io/ig-privacy/`.
5. Paste `https://muribe0.github.io/ig-privacy/#privacy` and `https://muribe0.github.io/ig-privacy/#terms` into the Meta App Dashboard.

---

## Spec Self-Review

- No TBDs or placeholders.
- Privacy and Terms sections are consistent with the read-only, test-only scope.
- Permissions table matches exactly what the app does (posts, comments, @mentions — all read).
- Scope is narrow and focused: one HTML file, two anchored sections, GitHub Pages.
