# AI-Powered Content Publishing Workflow

Reduce **45 minutes** of manual formatting/publishing to **under 3 minutes** per article — with consistent SEO output.

> Built for content-heavy teams using Google Docs → WordPress. The workflow runs in Make.com, uses OpenAI for excerpt + HTML formatting, and posts directly to WordPress. Optional Slack pings confirm success.

---

## ✨ What It Does

- Pulls article drafts from **Google Docs** listed in a **Google Sheets** content calendar  
- Generates **SEO excerpt (20–50 words)** with consistent brand voice  
- Converts content to **WordPress-ready HTML** (H2/H3, lists, paragraphs, code, links)  
- Optimizes **URL slugs**, **meta description**, author, and publish date  
- **Publishes** on WordPress and optionally posts a **Slack notification**

**Result:** 10× faster publishing + fewer mistakes and a consistent structure across posts.

---

## 📈 Why It Matters

Typical teams spend **45–60 minutes per post** on formatting/publishing. Error-prone, inconsistent, and slow.  
This system cuts that to **~3 minutes** end-to-end and standardizes structure (headings, lists, excerpt, slug).

**Example ROI (per 20 posts/month):**
- Manual: 45 min × 20 = **15 hours**
- Automated: ~3 min × 20 ≈ **1 hour**
- If a content manager costs $50/hr → **$700+** saved monthly (and faster time-to-live).  
- At 80 posts/month → **$2,800+** saved monthly; **$33k+** annually.

> Agencies easily package this as a $3.5k–$6k implementation with near‑immediate payback.

---

## 🧠 How It Works (6 Steps)

1. **Content Planning Hub (Google Sheets)**  
   Tracks titles, word counts, keywords, Google Doc links; filters up to 3 posts at a time for batch publishing.

2. **Document Extraction (Google Docs)**  
   Extracts Doc ID from the shared URL; fetches structured content.

3. **AI Excerpt Generation (OpenAI)**  
   Creates a 20–50 word SEO‑friendly excerpt in your brand voice.

4. **Intelligent HTML Conversion (OpenAI)**  
   Converts body to clean WordPress HTML; applies H2/H3/list/paragraph rules and removes redundant titles.

5. **SEO Optimization (Make.com logic)**  
   Derives URL slug from the primary keyword; sets publish date, author, and meta description.

6. **One‑Click Publishing (WordPress)**  
   Posts to WordPress via REST API; optional Slack ping confirms the published URL.

---

## 🗺️ Architecture (Mermaid)

```mermaid
flowchart LR
A[Google Sheets<br/>Content Calendar] --> B(Make.com Scenario)
B --> C[Google Docs<br/>Fetch Content]
C --> D[OpenAI<br/>Excerpt Prompt]
C --> E[OpenAI<br/>HTML Prompt]
D --> F[SEO Excerpt]
E --> G[WordPress-ready HTML]
F --> H[Make.com SEO/Slug/Meta]
G --> H
H --> I[WordPress REST API<br/>Publish Post]
I --> J[Slack Notification (optional)]
```

---

## 🚀 Quick Start

### 1) Clone or Download
```bash
git clone https://github.com/yourname/ai-content-publishing-workflow.git
cd ai-content-publishing-workflow
```

### 2) Import the Make.com Scenario
- Open **Make.com** → Scenarios → **Import blueprint**
- Select the JSON inside `make/blueprint.placeholder.json` (replace with your actual export later)
- Connect these modules during import:
  - **OpenAI** (GPT‑4o / GPT‑4.1‑mini or your choice)
  - **Google Sheets** and **Google Docs**
  - **WordPress** (Application Password / Basic Auth)
  - **Slack** (optional)

### 3) Prepare the Content Calendar
- Copy the included CSV template into Google Sheets: `sheets/content_calendar_template.csv`
- Required columns (order matters):  
  `Title,Primary Keyword,Google Doc Link,Author,Publish Date,Status`
- Status values: `Ready`, `Queued`, `Published` (use whatever works; scenario filters by `Ready` by default)

### 4) Configure Secrets
Create `.env` (or store secrets in Make.com connection settings):
```
OPENAI_API_KEY=sk-...
WORDPRESS_URL=https://your-site.com
WP_USERNAME=your-user
WP_APP_PASSWORD=xxxx-xxxx-xxxx-xxxx
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/...
```

### 5) Drop In the Prompts
Edit or reuse the prompts in `prompts/`:
- `excerpt_prompt.txt` (20–50 words, SEO + voice guidelines)
- `html_prompt.txt` (heading rules, lists, links, code blocks, title handling)

### 6) Test
- Set 1–3 rows in your sheet to `Ready`
- Run the scenario once in **Make.com** (manual) and confirm publish → switch to scheduled

---

## ⚙️ Implementation Notes

- **Doc ID extraction:** Handles typical Google share links; use text functions or Make mappers to normalize.
- **Rate limiting:** Batch in groups of 1–3 posts per run to avoid API contention.
- **Error handling:** Guard for empty docs, permission errors, or missing columns.
- **HTML safety:** Keep author‑supplied HTML; normalize headings; never double‑wrap titles.
- **Slug logic:** Prefer primary keyword; kebab‑case; drop stopwords; ASCII‑only.
- **Brand voice:** Tweak the excerpt prompt for tone/voice consistency.

---

## 🧩 Files in This Repo

```
ai-content-publishing-workflow/
├─ README.md
├─ .gitignore
├─ LICENSE
├─ .env.example
├─ docs/
│  ├─ wordpress-setup.md
│  ├─ make-import-guide.md
│  └─ faq.md
├─ prompts/
│  ├─ excerpt_prompt.txt
│  └─ html_prompt.txt
├─ sheets/
│  └─ content_calendar_template.csv
├─ make/
│  └─ blueprint.placeholder.json
└─ src/
   └─ (optional helpers if you use custom webhooks/functions)
```

---

## 🔐 WordPress Setup (Summary)

- Use WordPress **Application Passwords** (or Basic Auth on staging) for the REST API.
- Minimum capability: `author` or higher to create posts via API.
- If using security plugins/CDN, allowlist the Make.com IPs and route.

See `docs/wordpress-setup.md` for screenshots & details.

---

## 💸 Costs & Model Choices

- **OpenAI**: Excerpt + formatting prompts are light; typical $40–$80/month at medium volumes.
- **Make.com**: Starter plans often suffice; scale by runs and operations.
- **Trade-offs**: GPT‑4o is highest quality; GPT‑4.1‑mini or GPT‑3.5‑turbo variants reduce cost with minor quality loss.

---

## 🛣️ Roadmap Ideas

- Image alt‑text generation (vision models)  
- Auto‑internal linking based on topic map  
- Syndication to Webflow/Ghost/Medium  
- Auto‑social (LinkedIn/Twitter) snips per post  
- GA4 “publish” event + dashboards

---

## 🤝 Who Is This For?

- Digital marketing agencies with high content volume  
- Publishers managing multiple blogs  
- Content teams with publishing bottlenecks  
- SEO teams needing consistent structure

---

## 📝 License

MIT — see `LICENSE`.

---

## 🙋 FAQ (short)

- **Can I preview drafts first?** Yes; change the scenario to create drafts instead of publish.  
- **Does it support images?** Yes; if images are in the Doc, fetch and upload via WP Media API (add-on step).  
- **Multi‑site?** Duplicate the scenario per site or make the target site a variable.  
- **Non‑WordPress?** Use a different publishing module (Webflow, Ghost, custom webhook).

---

## 🧪 Demo Content

Try the example row in `sheets/content_calendar_template.csv` and change the Doc link to one you can share with the scenario’s Google account.

> Questions or contributions welcome — PRs encouraged!
