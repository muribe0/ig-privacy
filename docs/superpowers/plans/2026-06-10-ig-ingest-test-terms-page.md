# ig-ingest-test Terms & Privacy Policy Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and publish a single combined Privacy Policy + Terms of Service HTML page for the `ig-ingest-test` Meta developer app at `https://muribe0.github.io/ig-privacy/`.

**Architecture:** Single `index.html` at repo root with two anchored sections (`#privacy`, `#terms`). Inline CSS, no JavaScript, no dependencies. Published via GitHub Pages from the `main` branch root.

**Tech Stack:** HTML5, inline CSS, GitHub Pages.

---

## File Map

| File | Action | Responsibility |
|---|---|---|
| `index.html` | Create | Combined Privacy Policy + Terms of Service page |
| `docs/superpowers/specs/2026-06-10-ig-ingest-test-terms-design.md` | Already exists | Design reference |

---

### Task 1: Create `index.html`

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create the file**

Create `/home/muribe/CursorProjects/ig-privacy/index.html` with the full contents below:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ig-ingest-test — Privacy Policy & Terms of Service</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      font-size: 16px;
      line-height: 1.7;
      color: #1a1a1a;
      background: #fafafa;
      padding: 2rem 1rem;
    }

    .container {
      max-width: 760px;
      margin: 0 auto;
      background: #fff;
      border: 1px solid #e5e5e5;
      border-radius: 8px;
      padding: 3rem 3.5rem;
    }

    header {
      margin-bottom: 3rem;
      border-bottom: 2px solid #e5e5e5;
      padding-bottom: 1.5rem;
    }

    header h1 {
      font-size: 1.6rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      margin-bottom: 0.4rem;
    }

    header p {
      font-size: 0.9rem;
      color: #666;
    }

    nav {
      display: flex;
      gap: 1.5rem;
      margin-bottom: 3rem;
    }

    nav a {
      font-size: 0.9rem;
      color: #0066cc;
      text-decoration: none;
      font-weight: 500;
    }

    nav a:hover { text-decoration: underline; }

    section {
      margin-bottom: 3.5rem;
      scroll-margin-top: 2rem;
    }

    section h2 {
      font-size: 1.25rem;
      font-weight: 700;
      margin-bottom: 1.5rem;
      padding-bottom: 0.5rem;
      border-bottom: 1px solid #e5e5e5;
    }

    section h3 {
      font-size: 1rem;
      font-weight: 600;
      margin-top: 1.5rem;
      margin-bottom: 0.5rem;
      color: #333;
    }

    section p {
      margin-bottom: 0.75rem;
      color: #333;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin: 1rem 0 1.5rem;
      font-size: 0.88rem;
    }

    th {
      text-align: left;
      background: #f5f5f5;
      padding: 0.6rem 0.8rem;
      border: 1px solid #ddd;
      font-weight: 600;
    }

    td {
      padding: 0.6rem 0.8rem;
      border: 1px solid #ddd;
      vertical-align: top;
    }

    code {
      font-family: "SF Mono", "Fira Code", "Consolas", monospace;
      background: #f0f0f0;
      padding: 0.1em 0.4em;
      border-radius: 3px;
      font-size: 0.87em;
    }

    ul {
      padding-left: 1.4rem;
      margin-bottom: 0.75rem;
      color: #333;
    }

    ul li { margin-bottom: 0.3rem; }

    footer {
      margin-top: 2rem;
      padding-top: 1.5rem;
      border-top: 1px solid #e5e5e5;
      font-size: 0.82rem;
      color: #888;
    }

    @media (max-width: 600px) {
      .container { padding: 1.5rem 1.2rem; }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>ig-ingest-test</h1>
      <p>Meta Developer App &mdash; Privacy Policy &amp; Terms of Service</p>
    </header>

    <nav>
      <a href="#privacy">Privacy Policy</a>
      <a href="#terms">Terms of Service</a>
    </nav>

    <!-- ────────────────────────────────────────────── -->
    <section id="privacy">
      <h2>Privacy Policy</h2>

      <p><strong>Effective date:</strong> June 10, 2026</p>

      <p>
        This Privacy Policy describes how <strong>ig-ingest-test</strong> ("the App", "we", "us")
        handles information accessed through the Instagram Graph API. The App is a developer
        testing tool available exclusively to users who have been granted the Instagram Tester
        role in the Meta Developer Portal.
      </p>

      <h3>Information We Access</h3>
      <p>
        Through Instagram Login, the App requests the following permissions from the Instagram
        Graph API:
      </p>

      <table>
        <thead>
          <tr>
            <th>Permission</th>
            <th>Data accessed</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><code>instagram_business_basic</code></td>
            <td>
              Public profile information (name, biography, profile picture, follower and
              following counts); the user's own posts, reels, and stories (caption, media type,
              timestamp, permalink); media in which the user has been tagged or @mentioned
              via the <code>/me/tags</code> endpoint.
            </td>
          </tr>
          <tr>
            <td><code>instagram_business_manage_comments</code></td>
            <td>
              Comments posted on the user's own media, including comments that @mention the
              user. Access is read-only.
            </td>
          </tr>
        </tbody>
      </table>

      <p>
        No other permissions are requested. The App does not access direct messages,
        advertising data, insights, or any Facebook account information.
      </p>

      <h3>How We Use This Information</h3>
      <p>
        All data is fetched solely for <strong>developer testing purposes</strong>. Specifically:
      </p>
      <ul>
        <li>Data is retrieved transiently to verify that API calls return expected responses.</li>
        <li>No data is stored in any database, file, log, or persistent storage of any kind.</li>
        <li>No analysis, inference, scoring, classification, or conclusions are derived from the data.</li>
        <li>No data is displayed publicly or shared with any third party.</li>
        <li>No data is used for commercial purposes.</li>
      </ul>

      <h3>Data Retention</h3>
      <p>
        We retain no data. Information fetched from the Instagram Graph API exists only
        in memory for the duration of the API call and is immediately discarded.
      </p>

      <h3>Third-Party Sharing</h3>
      <p>
        We do not sell, trade, rent, or otherwise share any accessed data with third parties.
      </p>

      <h3>Children's Privacy</h3>
      <p>
        The App is a developer tool not directed at children. It is accessible only to
        users explicitly authorized via the Meta Developer Portal.
      </p>

      <h3>Contact</h3>
      <p>
        Questions about this Privacy Policy can be directed to:
        <a href="mailto:mauriciouriberollano@gmail.com">mauriciouriberollano@gmail.com</a>
      </p>
    </section>

    <!-- ────────────────────────────────────────────── -->
    <section id="terms">
      <h2>Terms of Service</h2>

      <p><strong>Effective date:</strong> June 10, 2026</p>

      <p>
        These Terms of Service govern your use of <strong>ig-ingest-test</strong>, a Meta
        developer testing application that reads Instagram account data via the
        Instagram Graph API using Instagram Login. By using the App, you agree to these terms.
      </p>

      <h3>What the App Does</h3>
      <p>
        ig-ingest-test performs read-only access to the following Instagram data on behalf
        of authorized testers:
      </p>
      <ul>
        <li>The user's own posts, reels, and stories.</li>
        <li>Comments on the user's own media.</li>
        <li>Posts and comments in which the user has been @mentioned.</li>
      </ul>
      <p>
        The App does not publish, modify, delete, or interact with any Instagram content.
        All operations are strictly read-only.
      </p>

      <h3>Authorized Users</h3>
      <p>
        Access to ig-ingest-test is restricted to users who have been explicitly added as
        <strong>Instagram Testers</strong> in the Meta Developer Portal for this application.
        Unauthorized use is not permitted.
      </p>

      <h3>Permitted Use</h3>
      <p>Use of the App is permitted only for:</p>
      <ul>
        <li>Read-only API integration testing within the Meta development environment.</li>
        <li>Verifying Instagram Graph API responses during application development.</li>
      </ul>

      <h3>Prohibited Use</h3>
      <p>You may not use the App to:</p>
      <ul>
        <li>Store, redistribute, or publish any data fetched from the Instagram API.</li>
        <li>Draw conclusions, inferences, or profiles from fetched data.</li>
        <li>Use fetched data for any commercial purpose.</li>
        <li>Access data on behalf of users who have not been authorized as Testers.</li>
        <li>Circumvent Meta's Platform Policies or Instagram's Terms of Use.</li>
      </ul>

      <h3>Instagram API Permissions Used</h3>
      <table>
        <thead>
          <tr>
            <th>Permission</th>
            <th>Purpose</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><code>instagram_business_basic</code></td>
            <td>Read user profile, own posts, and media where user is @mentioned.</td>
          </tr>
          <tr>
            <td><code>instagram_business_manage_comments</code></td>
            <td>Read comments on user's own media (read-only, no modification).</td>
          </tr>
        </tbody>
      </table>

      <h3>Disclaimer</h3>
      <p>
        ig-ingest-test is provided <strong>as-is</strong> for testing purposes only, with no
        warranties of any kind, express or implied. The developer is not liable for any
        damages or issues arising from use of the App.
      </p>

      <h3>Changes</h3>
      <p>
        These terms may be updated at any time. Continued use of the App after changes
        constitutes acceptance of the updated terms.
      </p>

      <h3>Contact</h3>
      <p>
        Questions about these Terms can be directed to:
        <a href="mailto:mauriciouriberollano@gmail.com">mauriciouriberollano@gmail.com</a>
      </p>
    </section>

    <footer>
      <p>ig-ingest-test &mdash; Meta Developer App &mdash; Last updated June 10, 2026</p>
    </footer>
  </div>
</body>
</html>
```

- [ ] **Step 2: Verify the file exists and is well-formed**

```bash
wc -l /home/muribe/CursorProjects/ig-privacy/index.html
# Expected: ~200+ lines
grep -c "id=" /home/muribe/CursorProjects/ig-privacy/index.html
# Expected: 2 (privacy and terms sections)
```

- [ ] **Step 3: Commit**

```bash
cd /home/muribe/CursorProjects/ig-privacy
git add index.html docs/
git commit -m "feat: add combined privacy policy and terms of service page"
```

---

### Task 2: Push to GitHub and Enable GitHub Pages

**Files:**
- No file changes — repo settings + git push

- [ ] **Step 1: Push main branch to GitHub**

```bash
cd /home/muribe/CursorProjects/ig-privacy
git push -u origin main
```

Expected output: branch `main` pushed to `muribe0/ig-privacy`.

- [ ] **Step 2: Enable GitHub Pages via GitHub CLI**

```bash
gh api repos/muribe0/ig-privacy/pages \
  --method POST \
  -f source.branch=main \
  -f source.path=/
```

Expected: JSON response with `"url": "https://muribe0.github.io/ig-privacy/"` and `"status": "built"` (may say `"null"` initially — Pages takes 1-2 minutes to build).

- [ ] **Step 3: Confirm Pages is live**

```bash
gh api repos/muribe0/ig-privacy/pages | grep -E "url|status"
```

Expected: `"html_url": "https://muribe0.github.io/ig-privacy/"` and `"status": "built"`.

- [ ] **Step 4: Open the page and verify both sections render**

```bash
xdg-open "https://muribe0.github.io/ig-privacy/" 2>/dev/null || echo "Open manually: https://muribe0.github.io/ig-privacy/"
```

Check:
- Page loads with title "ig-ingest-test — Privacy Policy & Terms of Service"
- Nav links scroll to `#privacy` and `#terms`
- Both permission tables render correctly
- `mailto:` link is correct

- [ ] **Step 5: Record the URLs for the Meta App Dashboard**

Privacy Policy URL: `https://muribe0.github.io/ig-privacy/#privacy`
Terms of Service URL: `https://muribe0.github.io/ig-privacy/#terms`

Paste these into **Meta Developer Portal → App Settings → Basic → Privacy Policy URL / Terms of Service URL**.

---

## Self-Review

- **Spec coverage:** ✓ Single page (Option A), ✓ Instagram Login rationale documented in page, ✓ both permissions with full descriptions in both sections, ✓ Privacy: no storage/analysis/publishing, ✓ Terms: read-only scope + prohibited uses, ✓ GitHub Pages publishing steps.
- **Placeholders:** None.
- **Type consistency:** N/A (HTML/CSS, no types).
