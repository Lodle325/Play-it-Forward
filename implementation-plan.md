# Play it Forward: step-by-step implementation plan

This is the build checklist for the v1 one-page site. Follow the steps in order. Do not skip ahead to Cloudflare until the local page looks right on phone and desktop.

Product decisions live in [play-it-forward-site-plan.md](play-it-forward-site-plan.md). This file is only the how-to.

## Goal of v1

Ship a single scrolling page that tells anyone who visits:

- who Play it Forward is
- that it is the OC Student Chamber Initiative
- that students play music in nursing homes
- that kids can learn violin and French horn

Leave out contact forms, donate buttons, volunteer signup, events, analytics, payments, login, and a CMS.

## Files you will touch

| File | Job |
| --- | --- |
| `index.html` | Page structure and copy |
| `style.css` | Layout, colors, type, mobile styles |
| `script.js` | Mobile menu and in-page scrolling |
| `images/` | Compressed placeholder photos |

Keep the project as plain static files. No framework, no build step, no server code.

## Step 1. Confirm the starting files

1. Open the project folder: `Play it Forward`.
2. Confirm these files exist:
   - `index.html`
   - `style.css`
   - `script.js`
3. Create an `images` folder in the same directory.
4. Open `index.html` in a browser once so you know the current blank page.

Done when: the folder has the three site files plus an empty `images` folder.

## Step 2. Write the HTML skeleton

Open `index.html` and add a full HTML document.

1. Add `<!DOCTYPE html>`, `<html lang="en">`, `<head>`, and `<body>`.
2. In `<head>`, set:
   - charset `UTF-8`
   - viewport meta tag for mobile
   - page title: `Play it Forward | OC Student Chamber Initiative`
   - a short meta description using the one-sentence site description
   - a link to `style.css`
3. Before `</body>`, add a script tag for `script.js`.
4. Inside `<body>`, add these landmarks in this order:
   - `header` with the site name and nav
   - `main`
   - `footer`

Use this section order inside `main`:

1. `#hero`
2. `#mission`
3. `#nursing-homes`
4. `#lessons`
5. `#about`
6. `#photos`

Nav links must point to those IDs, for example `href="#mission"`.

Done when: the browser shows the section headings in order, even if the page is still unstyled.

## Step 3. Add the header and hero copy

In the header:

1. Show **Play it Forward**.
2. Show the subtitle **OC Student Chamber Initiative**.
3. Add nav links: Mission, Nursing Homes, Lessons, About, Photos.
4. Add a mobile menu button. Hide it on desktop with CSS later.

In the hero:

1. Repeat the name and subtitle if it helps the first screen.
2. Add this one-sentence intro, or a close rewrite of it:

   > Play it Forward is a student-led Orange County nonprofit that brings live music to nursing homes and teaches kids violin and French horn.

3. Do not add Donate, Contact, or Sign up buttons.

Done when: a visitor can tell the organization name, subtitle, and purpose from the first screen.

## Step 4. Write the Mission section

1. Add a heading: `Mission`.
2. Explain both problems in plain language:
   - nursing home residents often have little live music or connection
   - kids often lack a simple path into instrument lessons
3. Keep it to 2 short paragraphs or 3 short bullets.
4. Do not mention money, grants, or lesson prices.

Done when: the mission can be understood in under 20 seconds.

## Step 5. Write the Nursing Homes section

1. Add a heading: `Nursing Homes` or `Music in Nursing Homes`.
2. Describe what a visit is: students play live music for residents.
3. Say why it matters: music, company, and a break in the day.
4. Keep the tone warm and factual. Do not invent visit counts, partner facility names, or quotes you do not have.

Done when: a reader understands this program without needing a second page.

## Step 6. Write the Lessons section

1. Add a heading: `Lessons` or `Instrument Lessons for Kids`.
2. Say that Play it Forward teaches kids how to play instruments.
3. State clearly that lessons currently cover **violin** and **French horn** only.
4. Do not list piano, guitar, or other instruments.
5. Do not mention tuition, scholarships, or sign-up forms.

Done when: the page cannot be misread as a full music school.

## Step 7. Write the About section

1. Add a heading: `About`.
2. Explain that Play it Forward is the OC Student Chamber Initiative.
3. Say it is student-led and based in Orange County.
4. Use placeholder founder or group copy that is easy to replace later. Mark placeholders clearly in the HTML comments, for example `<!-- Replace with real about story -->`.
5. Do not invent awards, partner names, or student counts.

Done when: the about text is honest, short, and easy to swap.

## Step 8. Add the Photos section

1. Add a heading: `Photos`.
2. Create a gallery of 4 to 6 images.
3. Use local files in `images/`, not hotlinked web images.
4. Give every image useful `alt` text, such as `Students playing violin for nursing home residents` or `Placeholder photo of a French horn lesson`.
5. If real photos are not ready, use simple local placeholder images and label them as placeholders in `alt` text.

Done when: the gallery loads from the `images` folder with no broken image icons.

## Step 9. Add the footer

1. Show `Play it Forward`.
2. Show `OC Student Chamber Initiative`.
3. Show `Orange County`.
4. Show the copyright year, `2026`.
5. Do not add email, phone, social links, or a contact form yet.

Done when: the page ends with a clear identity block.

## Step 10. Prepare the images

1. Choose or create 4 to 6 photos for the gallery, plus an optional hero image.
2. Export them as `.jpg` or `.webp`.
3. Keep each file well under Cloudflare’s **25 MiB** limit. Aim for a few hundred KB each.
4. Name files simply:
   - `images/hero.jpg`
   - `images/nursing-home-1.jpg`
   - `images/lesson-violin.jpg`
   - `images/lesson-horn.jpg`
   - `images/students-1.jpg`
5. If a file is too large, resize the width to about 1600px and compress it again.

Done when: every image used in `index.html` exists on disk and is small enough to load quickly.

## Step 11. Style the page

Open `style.css` and style in this order.

### 11a. Base styles

1. Set a readable system font stack.
2. Set a warm, simple color palette: off-white background, dark text, one accent color.
3. Remove default body margin.
4. Set comfortable line height and max content width, around `1100px`.
5. Make images `max-width: 100%` and `height: auto`.

### 11b. Header and nav

1. Make the header easy to scan.
2. Lay nav links in a row on desktop.
3. Keep the mobile menu button hidden on wide screens.

### 11c. Sections

1. Give each section vertical padding.
2. Use a clear heading style.
3. On desktop, allow two-column layouts where they help, such as text beside a photo.
4. On phones, stack everything in one column.

### 11d. Gallery and footer

1. Make the photo gallery a responsive grid.
2. Keep footer text smaller and quieter than body text.

### 11e. Mobile menu styles

1. On small screens, hide the nav links until the menu button is pressed.
2. When `script.js` adds an open class, show the links as a stacked list.

Done when: the unstyled browser page now looks like a simple nonprofit one-pager.

## Step 12. Add the small JavaScript

Open `script.js` and add only what the page needs.

1. Select the menu button and the nav.
2. On button click, toggle an open class on the nav.
3. Update `aria-expanded` on the button so the menu is accessible.
4. When a nav link is clicked, close the mobile menu.
5. Optional: enable smooth scrolling for in-page links if CSS `scroll-behavior: smooth` is not enough.
6. Do not add analytics, form handling, or gallery lightboxes in v1.

Done when: on a narrow window, the menu opens, closes, and jumps to the right section.

## Step 13. Check the page locally

Open `index.html` in a browser and walk this list.

### Desktop

1. Name, subtitle, and intro are visible without scrolling past the hero.
2. Every nav link jumps to the matching section.
3. Mission, nursing homes, lessons, about, and photos are all present.
4. Lessons mention only violin and French horn.
5. No donate, contact, volunteer, or event UI appears.
6. Images load. No broken icons.
7. Footer shows name, Orange County, and 2026.

### Phone-width

1. Narrow the browser or use device mode.
2. Text stays readable. Nothing overflows sideways.
3. The menu button opens and closes the nav.
4. Sections stack cleanly.
5. Gallery images stay inside the screen.

### Copy check

1. The page is informational only.
2. Placeholder about text is obvious enough to replace later.
3. No invented stats, prices, or partner names.

Done when: both widths pass and the copy matches the product plan.

## Step 14. Deploy to Cloudflare Pages

Use Direct Upload for the first launch. This needs no build step.

1. Log in to the Cloudflare dashboard.
2. Go to **Workers & Pages**.
3. Create an application and choose the Pages drag-and-drop / Direct Upload path.
4. Name the project something like `play-it-forward`.
5. Upload the site files:
   - `index.html`
   - `style.css`
   - `script.js`
   - the `images` folder
6. Do not upload the markdown plan files unless you want them public. Prefer uploading only the site files.
7. Deploy.
8. Open the `*.pages.dev` URL Cloudflare gives you.
9. Repeat the desktop and phone checks on the live URL.

Cloudflare limits that matter here:

- static requests are free and unlimited
- each file must be 25 MiB or smaller
- drag-and-drop Direct Upload allows up to 1,000 files
- a Direct Upload project cannot switch to Git deploys later
- do not add Pages Functions, a Worker script, or `run_worker_first` for v1

Done when: the live Cloudflare URL shows the same page you checked locally.

## Step 15. Optional custom domain

Skip this until the `pages.dev` site looks right.

1. In the Pages project, open custom domains.
2. Add the domain you want, if you already own one.
3. Follow Cloudflare’s DNS instructions.
4. Recheck the live site on the custom domain.

Done when: the custom domain loads the same one-page site.

## Step 16. After launch, later work only

Do not start these until v1 is live:

1. Replace placeholder photos and about copy with real material.
2. Add a contact path.
3. Add donate, volunteer, or events if the organization is ready.
4. Add analytics and track:
   - `page_view`
   - `section_view`
   - `nav_click`
   - `scroll_depth`
   - `photo_open` if a lightbox is added later

## Build order summary

1. Confirm files and create `images/`.
2. Write the HTML skeleton and section IDs.
3. Add header, hero, mission, nursing homes, lessons, about, photos, and footer copy.
4. Compress and add images.
5. Style desktop and mobile.
6. Add the mobile menu script.
7. Check locally on desktop and phone.
8. Deploy with Cloudflare Pages Direct Upload.
9. Recheck the live URL.
10. Add a custom domain later if needed.

## Stop rules

Stop and fix the page before deploying if any of these are true:

- the page is more than one HTML page
- lessons mention instruments other than violin and French horn
- the page asks for money or contact details
- an image is missing or larger than 25 MiB
- the layout breaks on a phone-width screen
