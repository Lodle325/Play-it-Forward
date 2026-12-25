# Play it Forward one-page site

Build a beginner-friendly, one-page informational site for Play it Forward (OC Student Chamber Initiative) in plain HTML/CSS/JS, then deploy it as a static site on Cloudflare.

## What we learned

- **Name:** Play it Forward
- **Subtitle:** OC Student Chamber Initiative
- **Purpose of v1:** Inform anyone who lands on the page. No donate, contact, volunteer, or events yet.
- **Programs:** Music visits in nursing homes, plus kids’ instrument lessons. Lessons currently cover **violin** and **French horn** only.
- **Funding:** Not set up yet. The site should not imply donations, fees, or grants.
- **Stack:** Plain HTML, CSS, and a little JavaScript. Existing empty files: [index.html](index.html), [style.css](style.css), [script.js](script.js).
- **Hosting:** Cloudflare. Analytics later.
- **Competitors:** Ignore for this version.

## 1. One-sentence website description

Play it Forward is a student-led Orange County nonprofit that brings live music to nursing homes and teaches kids violin and French horn.

## 2. Target user

Anyone who wants to understand the organization: community members, families, nursing home staff, students, and future supporters. The page is written in plain language so a first-time visitor can get the story without already knowing the group.

## 3. Core use case

A visitor opens the one-page site, reads who Play it Forward is, learns about nursing-home music visits and kids’ lessons, and leaves knowing what the nonprofit does.

## 4. MVP feature list

Keep v1 to a single scrolling page:

- Sticky or simple top nav with in-page links: Mission, Nursing Homes, Lessons, About, Photos
- Hero: name, subtitle, one-sentence intro
- Mission: why the group exists (connection for elders and music access for kids)
- Nursing homes: what a visit is and why it matters
- Lessons: kids’ instrument teaching, clearly limited to violin and French horn
- About: short OC Student Chamber Initiative / student-led story, with placeholder copy you can replace
- Photos: simple gallery using local placeholder images
- Footer: organization name, Orange County, copyright year
- Mobile-friendly layout
- Light JavaScript only if needed (for example, a mobile menu)

Leave out for later: contact form, donate button, volunteer signup, events, analytics, payments, login, CMS.

## 5. Analytics events to track later

You asked to skip analytics on this first version. When you add it, track:

- `page_view` — someone opened the site
- `section_view` — Mission, Nursing Homes, Lessons, About, or Photos entered the screen
- `nav_click` — a top-nav link was used
- `scroll_depth` — 25%, 50%, 75%, 100% of the page
- `photo_open` — a gallery image was opened, if you add a lightbox later

Do not add donate, form, or volunteer events until those features exist.

## 6. Simple beginner build plan

```mermaid
flowchart TD
  writeCopy[Write page copy in index.html]
  stylePage[Style layout in style.css]
  addJs[Add small script.js helpers]
  addImages[Add compressed photos]
  previewLocal[Open index.html locally]
  deployCf[Deploy static files to Cloudflare]
  writeCopy --> stylePage --> addJs --> addImages --> previewLocal --> deployCf
```

**Build**

1. Fill [index.html](index.html) with semantic sections and real headings.
2. Style [style.css](style.css): readable type, warm nonprofit look, stacked layout on phones, two-column sections on desktop where useful.
3. Keep [script.js](script.js) tiny: mobile nav toggle and smooth in-page scrolling.
4. Put images in an `images/` folder. Compress them. Cloudflare’s hard cap is **25 MiB per file**, so photos should stay well under that.
5. Open `index.html` in a browser and check phone + desktop widths.

**Cloudflare limits that matter for this site**

Cloudflare currently steers new static HTML sites toward **Workers Static Assets**, and still supports **Cloudflare Pages**. For this one-pager, either path works if the site stays static: HTML, CSS, JS, and images only.

Free-plan limits that apply:

- Static file requests are free and unlimited
- Up to 20,000 files per site/version
- Each file max 25 MiB
- No server code needed for v1
- Pages Functions / Worker scripts are a separate quota (100,000 requests/day on Free) and are unnecessary until you add a contact form or similar
- Pages drag-and-drop Direct Upload allows 1,000 files and cannot switch to Git deploys later
- Pages Git deploys: 500 builds/month on Free, 1 build at a time

**Deploy recommendation**

Use Cloudflare Pages Direct Upload (drag and drop) for the first launch: no build step, matches the three existing files, and stays inside the free static-hosting limits. Add a custom domain later if you have one. Do not add Pages Functions, a Worker script, or `run_worker_first` on v1, so every visit stays a free static request.

**Copy rules for v1**

- Say violin and French horn only
- Do not mention donations, lesson prices, or grants
- Do not add a contact form yet
- Use honest placeholder photos and about-text you can swap later

## After you approve

I will write the one-page site in the existing files, add placeholder images, check it in the browser, and leave deploy steps you can follow in Cloudflare.
