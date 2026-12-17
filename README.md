# nihiramusic.in: website guide

This is the website "The Sound of (Nihira)Music" for Nihira Joshi. It is a plain static site: no build step, no database.
**All text, songs, events, news and awards live in the `data/` folder.** You never need to touch the code to update content.

## Editor's guide (one page)

There are two ways to change the website. Both save a new version on GitHub; the site updates by itself
1–3 minutes later. Every change is checked automatically first (see "If something goes wrong").

### A. With forms: Pages CMS (recommended)

**Set up once (5 minutes):**
1. Go to https://app.pagescms.org and **Sign in with GitHub**.
2. When asked, **install the Pages CMS GitHub App** and give it access to the repository `nihiramusic-website` only.
3. Open the repository (branch `master`). The left menu shows: News, Events, Recognition (awards), Originals, Playback,
   Music (cover songs), Performances (concerts), Poetic Treasures, Home page text.
4. Optional: to let someone without a GitHub account edit, invite them by e-mail (Pages CMS → Collaborators).

**Everyday use:**
- Open a section, e.g. **Events**. Entries are folded; click one to open it, or **Add an entry** at the end of the
  list. Order does not matter: the website sorts by date.
- Fill in the fields. Each field has a short explanation underneath. Things to know:
  - **ID**: a unique short name with lowercase letters and dashes, e.g. `stuttgart-concert-2026`. Don't change it later.
  - **Dates** come from the date picker. **Times** are typed like `19:30`. Pick the venue's **time zone**.
  - **YouTube video code**: only the 11 characters after `v=` in the link, not the whole link.
  - **Images**: click the image field and **upload** a photo (JPG/WebP, about 1600 px wide, under 500 KB).
    It is stored in `assets/img/uploads/`. Always fill in the description below it.
  - **Source**: the web address where the information is published. It is never shown; it keeps the site trustworthy.
  - **Private note / Open question**: for yourself; never shown.
- Click **Save**. Pages CMS saves the whole file as one change.
- Upcoming shows go under **Events**; videos of past shows under **Concerts**.
- Videos of the **Poetic Thursdays** playlist appear on Poetic Treasures by themselves. Add an entry only to give a
  video a better title or a note. Poem **text** only for Nihira's own poems, never other poets' poems or song lyrics.

**Not in Pages CMS on purpose:** menu and site settings (`data/site.json`), legal texts (`data/legal.json`, change
only after legal advice), and everything written automatically (`data/youtube-latest.json`,
`data/events-calendar.json`, `data/images.json`, `sitemap.xml`, `robots.txt`, `news/feed.xml`,
`events/calendar.ics`, the generated blocks in the `index.html` files). Concerts in the linked Google calendar
appear on the Events page automatically and are not listed in the Events form.

**First time only, please check:** after your first save, open the repository on github.com → **Commits** → the
newest commit "Update data/... (via Pages CMS)". It should show only the lines you changed (formatting changes
of the file are fine). If private notes or sources disappeared, tell the developer.

### B. Directly on github.com (for everything else)

Open the repository → `data/` → the file → **pencil icon** → change → **Commit changes**. Rules are in section 3
below; copy-paste templates in section 4. Each file starts with a `"_help"` note explaining its fields.

### If something goes wrong

- After each save, GitHub runs **Check content**. A green ✓ in **Actions** means all is well.
- A red ✗ means a mistake was found. **The live website is not changed** (it keeps its last good version) until
  it is fixed. Click the red run → **Check content** / **Deploy site** → read the message. It names the file, the
  entry and what to do, for example:
  `data/events.json: event #3 "Live in Stuttgart" (id: stuttgart-concert-2026): 'date' is "05.12.2026". Write dates as YYYY-MM-DD … "2026-12-05".`
- Fix it (in Pages CMS or with the pencil on GitHub) and save again. The site then updates by itself.
- Yellow "warnings" (e.g. an unknown field name, a missing source) don't stop the site; look at them when you can.
- Undo a change: github.com → **Commits** → open the commit → **⋯ → Revert** (or ask the developer).
- Check on your own computer: `python3 tools/validate_data.py`.

## 1. Look at the site on your own computer

1. Install Python 3 (Mac/Linux usually have it; on Windows get it from python.org).
2. Open a terminal in this folder (the one containing `index.html`) and run:
   ```
   python3 -m http.server
   ```
3. Open http://localhost:8000 in your browser. Press `Ctrl+C` in the terminal to stop.

Opening `index.html` by double-clicking does **not** work (browsers block loading the data files that way).

## 2. Put the site online with GitHub Pages

**First time:**
1. Create a free account at github.com and click **New repository**. Name it e.g. `nihiramusic-website`, set it to **Public**, and create it.
2. Click **uploading an existing file**, drag in **everything inside** this folder (including the hidden `.github` folder), and click **Commit changes**.
   - Hidden folders are easy to miss when dragging. If `.github` is missing afterwards, use GitHub Desktop (desktop.github.com).
3. **Settings → Pages → Build and deployment → Source: GitHub Actions.**
4. **Settings → Actions → General → Workflow permissions → Read and write permissions → Save.**
5. **Actions → Deploy site → Run workflow.** After 1–2 minutes the site is live at `https://<your-username>.github.io/<repository-name>/`.
6. **Actions → YouTube sync → Run workflow** once. It fills "Latest videos", collects missing video titles, reads the Poetic Treasures playlist and copies thumbnails. Afterwards it runs every day, and the site republishes itself after each run.

**Updating from Milestone 4 (site already online on nihiramusic.in):**
1. Pull the latest version first (the automatic workflows commit every day), then copy **only the files listed
   in `docs/CHANGELOG.md` under M5** over your copy (including the hidden `.github/workflows/` folder: one new file,
   `localize-images.yml`), commit and push.
2. **Actions → Localize images → Run workflow** once (section 2b). The site republishes itself afterwards.
3. Work through `docs/M5-DOMAIN-CUTOVER.md`, section 3 (HTTPS, Search Console, share previews).

**Updating from Milestone 3 (site already online):**
1. Upload all files of the new ZIP over the old ones, including the hidden `.pages.yml` file and `.github/workflows/`
   (one new file: `validate-data.yml`), and the new folder `assets/img/uploads/`.
2. **Then run Actions → YouTube sync and Actions → Calendar sync once.** The ZIP contains snapshots of the
   automatically written files (`data/youtube-latest.json`, `data/images.json`, `data/events-calendar.json`);
   uploading it can replace newer versions, and the two syncs bring them up to date again.
   (This is why "Latest videos" was empty after the Milestone 3 upload.)
3. Set up Pages CMS (Editor's guide, A).

**Updating from Milestone 2 (site already online):**
1. Upload all files of the new ZIP over the old ones (including `.github/workflows/`, which has two new files).
2. Run **Actions → Deploy site**, then **Actions → SEO files** once. Nothing else changes in the settings.
3. Optional: link a Google or Outlook calendar (section 5b).

**Updating from Milestone 1 (site already online):**
1. Upload all files of the new ZIP over the old ones (same steps as above; GitHub replaces changed files).
2. Change **Settings → Pages → Source** from "Deploy from a branch" to **GitHub Actions**.
3. Run **Actions → Deploy site**, then **Actions → YouTube sync**.

The custom domain `nihiramusic.in` is set in **Settings → Pages → Custom domain** (done in Milestone 5).
The `CNAME` file in this folder only records it: GitHub ignores it when the site is deployed by a workflow, as here.
Never delete the custom domain in the settings unless you want the site to leave nihiramusic.in.

## 2b. Copy the images off Hostinger (once, before the Hostinger plan ends)

The photos still live on the old Hostinger site. Copy them into this website. **Easiest (no computer setup):**
on github.com open **Actions → Localize images → Run workflow**. It downloads the images, commits them, and the
site republishes itself. Do it now: Home loads faster with local images. Check again before **2028-09-27**,
when the Hostinger plan ends (auto-renew is off; never click Renew).

**Alternative on your own computer:**
1. Open a terminal in this folder (it needs internet) and run:
   ```
   python3 tools/localize_assets.py --dry-run   # shows what it will do
   python3 tools/localize_assets.py             # downloads and rewrites
   ```
2. It saves the images in `assets/img/` (photos also in smaller sizes for phones), changes the paths in `data/`,
   writes sizes to `data/images.json` and points the share image of every page at the local copy.
3. Check the site locally (section 1), then upload the changed files: `assets/img/`, `data/`, and all `index.html` files.
It prints a list of anything it could not download; just run it again later. Running it twice is safe.

## 2c. Domain and accounts

| What | Where | Important dates |
|---|---|---|
| Domain `nihiramusic.in` | **BigRock** (registrar) | **Expires 2027-02-28, NOT yet renewed.** Renew early (several years is fine) and switch on auto-renew. If it lapses, the website **and e-mail** stop. |
| DNS (where the domain points) | **BigRock** (nameservers dns1–dns4.bigrock.in, since 2026-10-31) | Records: `docs/domain/dns-state-2026-10-31.md` |
| E-mail (2 mailboxes) | **BigRock / MailHostBox** | Unchanged by the move. Improvements are planned later (M6). |
| Website | **GitHub** repository `get2abhijit/nihiramusic-website`, GitHub Pages, deployed by GitHub Actions | Free; no end date |
| Old website | **Hostinger** website builder | Prepaid until **2028-09-27**, auto-renew off: nothing to cancel, never click Renew. Run "Localize images" before then (2b). |

- Calendar reminders for these dates: import `docs/domain/reminders.ics` into Google/Outlook/Apple Calendar.
- Never delete the DNS records `MX`, `TXT` (SPF, DKIM `20240229._domainkey`, `_dmarc`, `google-site-verification`,
  `_github-pages-challenge-get2abhijit`) or the `imap/pop/smtp/webmail` CNAMEs: e-mail, Google and GitHub need them.
- Old addresses that should forward to a new page: add a line to `data/redirects.json` (explained in the file).
- Rollback, HTTPS and the full cutover checklist: `docs/M5-DOMAIN-CUTOVER.md`.

## 3. Updating content

Open the repository on github.com, click into `data/`, click a file, then the **pencil icon** (Edit). Make the change and click **Commit changes**. The site updates within a minute or two.

Rules that keep things working:

- Every file starts with a `"_help"` note explaining its fields. Read it first.
- Dates are always `YYYY-MM-DD`, e.g. `"2026-12-05"`.
- Text goes in "straight double quotes". Between two entries there is a **comma**; after the **last** entry there is **no** comma.
- Order doesn't matter: newest-first sorting is automatic. Add new entries anywhere in the list.
- `id` must be unique, lowercase, with dashes: `"diwali-concert-2026"`.
- Leave a field out if you don't know it. Never guess facts.
- Fields starting with `_` (like `_todo`) are private notes and never shown.
- Upcoming events automatically move to "Past events" the day after they happen.
- Leave `title` empty (`""`) for a YouTube video and the site shows its YouTube title (collected daily).
- Website name, accent colour: `data/site.json` → `siteName` (text in brackets is shown in the accent colour) and `theme.accent` / `theme.accentDark` (e.g. `"#9C1C3F"`; keep it dark enough for white button text).

### Check before saving

You don't have to: every change is checked automatically and a broken file is never published (see
"If something goes wrong" in the Editor's guide). To check while editing on GitHub, copy the file into
https://jsonlint.com, or run `python3 tools/validate_data.py` on your computer.

## 4. Copy-paste templates

Paste inside the `"items": [ ... ]` list of the matching file. Remember the comma between entries.

**News** (`data/news.json`)
```json
{
  "id": "new-single-announcement",
  "date": "2026-11-15",
  "title": "New single out now",
  "summary": "One or two sentences shown in the list and on the home page.",
  "body": "Optional longer text.\n\nA blank line starts a new paragraph. **Bold** and [links](https://example.com) work.",
  "image": "",
  "link": "https://song.link/...",
  "linkLabel": "Listen now",
  "source": "where this information came from"
}
```

**Event** (`data/events.json`)
```json
{
  "id": "stuttgart-concert-2026",
  "title": "Live in Stuttgart",
  "date": "2026-12-05",
  "startTime": "19:00",
  "endTime": "21:30",
  "timezone": "Europe/Berlin",
  "venue": "Venue name",
  "city": "Stuttgart",
  "country": "Germany",
  "status": "scheduled",
  "ticketUrl": "https://...",
  "description": "Short description.",
  "source": "where this information came from"
}
```
`status` can be `scheduled`, `cancelled` or `sold-out`.

**Award** (`data/awards.json`)
```json
{
  "id": "award-name-2026",
  "year": 2026,
  "award": "Name of the award",
  "category": "Category",
  "work": "Song or album",
  "status": "Won",
  "organisation": "Who gives the award",
  "link": "https://proof-or-article",
  "highlight": true,
  "source": "https://proof-or-article"
}
```
`status`: `Won`, `Nominated` or `Finalist`. `highlight: true` shows it on the home page.

**Cover** (`data/covers.json`)
```json
{
  "id": "song-name-cover",
  "title": "Song name",
  "section": "hindi",
  "year": 2026,
  "videoId": "abcDEF12345",
  "originalArtist": "Original singer",
  "source": "https://www.youtube.com/watch?v=abcDEF12345"
}
```
The `videoId` is the part after `v=` in a YouTube link (or after `youtu.be/`). `section` is the tab:
`hindi`, `marathi`, `devotional`, `ghazals` or `unplugged`.

**Playback song** (`data/playback.json`)
```json
{
  "id": "song-name",
  "section": "films",
  "title": "Song name",
  "film": "Film name",
  "language": "Marathi",
  "year": 2026,
  "videoId": "",
  "matchTitle": ["song name"],
  "credits": "Music: … · Lyrics: …",
  "source": "https://…"
}
```
`section`: `films`, `title-tracks` or `jingles`. Leave `videoId` empty if the song is in that tab's YouTube
playlist: the page takes the video whose YouTube title contains the `matchTitle` words.

### Tabs, playlists and hiding a video (Playback, Covers, Originals)
- Website menu: Home · Playback (Originals, Films, Title tracks) · Music (Hindi, Marathi, Devotional, Ghazals,
  Unplugged, Poetic Treasures) · Performances · Events · News · Recognition. Page addresses never changed:
  Music = `covers/`, Performances = `concerts/`, Recognition = `awards/`.
- A tab without videos and without a playlist stays hidden (e.g. Jingles) until you add one. When Jingles are
  ready: add the playlistId in Playback → Tabs → Jingles, and the menu line
  `{ "id": "playback-jingles", "label": "Jingles", "path": "playback/#jingles" }` under Playback in `site.json`.
- A tab with `href` is a link to another page (Originals on Playback, Poetic Treasures on Music).
- **Playback** and **Covers** have tabs (`sections` at the top of the file). Each tab has its own address,
  e.g. `covers/#ghazals`, used by the sub-menu in `site.json`.
- A tab (or Originals as a whole) can have a `playlistId`: the code after `list=` in a YouTube playlist link.
  The daily **YouTube sync** copies that playlist; its videos appear automatically, newest first, with the
  YouTube title shortened before the first `|`. Run **Actions → YouTube sync → Run workflow** to see a
  change at once.
- Your own entries (`items`) always win: a playlist video that is already listed is not shown twice.
- **Hide a playlist video:** add its 11-character code to `hideVideoIds` (of the tab, or at the top of the file).
- Originals skip playlist videos whose title contains `lyric` (`excludeTitlePattern`), so lyrical versions of
  songs already listed don't appear twice.
- **New tab:** add a section (`id`, `label`, optional `playlistId`) and, if it should be in the menu, one line
  under `children` of Playback/Covers in `data/site.json`, e.g. `{ "id": "covers-folk", "label": "Folk", "path": "covers/#folk" }`.
- YouTube's playlist feed only lists the 15 most recently added videos. Older videos stay on the site once
  the sync has seen them; for a playlist with more than 15 videos, add the older ones as `items`.

### Award photos (e.g. Filmfare 2026)
1. Save the photos from Instagram/Facebook (only photos you may use; note the photographer).
2. Pages CMS → **Awards** → the award → **Photos** → add each photo with a short description → Save.
   (Without the CMS: upload them to `assets/img/uploads/` and list them under `"images"` as
   `{ "src": "assets/img/uploads/photo.jpg", "alt": "Nihira receiving the award" }`.)

**Original** (`data/originals.json`)
```json
{
  "id": "song-name",
  "title": "Song name",
  "type": "Single",
  "year": 2026,
  "date": "2026-11-15",
  "videoId": "abcDEF12345",
  "credits": "feat. Artist name",
  "description": "Optional text about the song.",
  "listenUrl": "https://song.link/...",
  "spotifyUrl": "https://open.spotify.com/track/...",
  "source": "where this information came from"
}
```
The newest release (by `date`, else `year`, else the YouTube upload date) is shown large at the top automatically; there is nothing to pin.

**Poem** (`data/poems.json`). Only Nihira's own poems as `text`; for other poets' poems add only the recitation `videoId`. Never song lyrics.
```json
{
  "id": "poem-name",
  "title": "कवितेचे नाव",
  "lang": "mr",
  "author": "Nihira Joshi-Deshpande",
  "date": "2026-11-15",
  "text": "First line\nSecond line\n\nNew stanza",
  "videoId": "",
  "source": "where it was published"
}
```
`lang`: `mr` Marathi, `hi` Hindi, `en` English. `\n` = new line, `\n\n` = new stanza.

**Menu item** (`data/site.json`, inside `"nav"`): `{ "id": "press", "label": "Press", "path": "press/" }`

## 4b. Press kit and booking page (`press-kit/`)

Edit **Press kit** in Pages CMS (or `data/presskit.json`).

- **Bios** follow the About text on the Home page by themselves (`fromAbout`: `first` = short, `all` = full). Give a version its own `text` instead if you want different wording. Visitors get a *Copy text* button.
- **Recognition** is automatic: every award with *Show on the Home page* ticked is listed (wins first). Untick *Show in the press kit* (`"pressKit": false`) on an award to leave it out.
- **Photos**: only photos with `"approved": true` are shown, each with a download link and a credit line when `credit` is filled in. Upload new photos in Pages CMS (they go to `assets/img/uploads/`). Please add the photographer's name.
- **Interviews** (videos of TV, radio or press interviews): add one entry per video under *Interviews and media appearances*. Only the YouTube code is needed; the title comes from YouTube automatically. Optional: `outlet` (channel or show), `date`, `description`. Newest first. Template:
  ```json
  { "id": "zee-marathi-interview-2026", "videoId": "XXXXXXXXXXX", "title": "", "outlet": "Zee Marathi", "date": "2026-05-01", "source": "https://www.youtube.com/watch?v=XXXXXXXXXXX" }
  ```
- **Downloads** (optional): put a file such as a one-page PDF in `assets/press/` (create the folder on github.com) and list it with a label and path.
- **Contact**: the e-mail is taken from `data/site.json` unless you type another one under *Booking contact*.
The link is in the footer (*Press kit*). Add it to the main menu with one line in `data/site.json` if you wish.

## 5. What runs automatically

- **Check content** (`.github/workflows/validate-data.yml`, after every change in `data/` or `assets/img/`): checks
  all data files (`tools/validate_data.py`). "Deploy site" runs the same check first and refuses to publish broken data.

- **YouTube sync** (`.github/workflows/youtube-sync.yml`, daily): updates `data/youtube-latest.json` (Home "Latest videos" and video titles) and copies thumbnails to `assets/img/yt/`. It never changes your other data files and only saves when something changed.
- **Deploy site** (`.github/workflows/pages.yml`): publishes the site after every change and after each YouTube sync, Calendar sync and Localize images run. It publishes only the website files (not `docs/`, `tools/` or this README). If the site doesn't update, open **Actions** and look for a red ✗; **Run workflow** on "Deploy site" retries.

- **SEO files** (`.github/workflows/seo-build.yml`, after each data change and daily): rewrites `sitemap.xml`, `robots.txt`, the news RSS feed `news/feed.xml`, the subscribable calendar `events/calendar.ics`, the structured data (JSON-LD) in the page heads and the short no-JavaScript overview on Home. Script: `tools/build_seo.py`. Never edit those files by hand; change `data/` instead. "Deploy site" runs the same script before publishing, so the live site is right even if this workflow has not finished.
- **Calendar sync** (`.github/workflows/calendar-sync.yml`, every 6 hours): copies events from a linked Google/Outlook calendar into `data/events-calendar.json`. Does nothing until you link one (section 5b).

- **Localize images** (`.github/workflows/localize-images.yml`, only by hand): copies external images into `assets/img/` (section 2b).
- **Forwarding pages**: `tools/build_seo.py` also turns every entry of `data/redirects.json` into a small page that forwards an old address. The 404 page forwards addresses with wrong upper/lower case or an `.html` ending by itself.

Everything also works by hand: `python3 tools/build_seo.py` (add `--check` to only see what would change).

## 5b. Link a Google or Outlook calendar (optional)

Then concerts you put in that calendar appear on the website by themselves (Events page and Home), at most 6 hours later. You can still type events into `data/events.json`; if both list the same show (same date and title), `events.json` wins.

1. Use a **separate calendar just for public concerts** (everything in it becomes public).
2. Get its **public iCal address** (ends in `.ics`):
   - **Google Calendar** (web): Settings → *Settings for my calendars* → choose the calendar → *Access permissions for events* → tick **Make available to public** → scroll to *Integrate calendar* → copy **Public address in iCal format**.
   - **Outlook.com / Microsoft 365** (web): Settings → Calendar → *Shared calendars* → *Publish a calendar* → choose the calendar, *Can view all details* → **Publish** → copy the **ICS** link.
   (Menu names change from time to time; search the help for "public iCal address" or "publish calendar" if they differ.)
3. On github.com: **Settings → Secrets and variables → Actions → New repository secret**. Name: `CALENDAR_ICS_URL`, value: the address. (A secret keeps the address out of the public files. Putting it in `data/site.json` → `calendar.icsUrl` also works.)
4. **Actions → Calendar sync → Run workflow.** After it and "Deploy site" finish, the events are online.

How calendar entries are read: the event title becomes the title, *Location* becomes the venue, the description is shown **with its formatting** (paragraphs, line breaks, bold, italic, bullet lists), **links in the description (booking pages, programme, any https:// address) become buttons below the event's text** (the words of the link, or "Book tickets" for ticket sites), a link in the event's URL field becomes the **Tickets** button, a cancelled event shows "Cancelled". Private events are skipped. A repeating event shows only its first date. Tip for the calendar description: write a link as a real link or on its own line (`Tickets: https://...`); the lead-in word is dropped because the button already says it. After a ZIP upload run **Actions → Calendar sync** once so existing events get their formatting and buttons.
On events typed into `events.json` you can add the same buttons yourself: `"links": [{"label": "Book tickets", "url": "https://..."}]`.
Optional, in `data/site.json` → `calendar`: `publicUrl` (link "Open the calendar" on the Events page), `showSubscribe: false` hides the subscribe box.

**Visitors can subscribe too:** the Events page has "Never miss a concert" buttons (Apple/Outlook, Google Calendar, copy address). They subscribe to `events/calendar.ics`, which contains every event on the website and refreshes in their calendar app automatically (Google refreshes it only every few hours).

## 5c. Search engines and sharing

- Page titles and descriptions are in each page's `index.html` (`<title>` and `<meta name="description">`). The rest is automatic from `data/site.json`: `siteUrl` (canonical links, sitemap, feed), `ogImage` (share picture, 1200 × 630 px), `artistName` / `artistAlternateName` (structured data for Google).
- Check the structured data: https://search.google.com/test/rich-results (enter a page address once the site runs on nihiramusic.in) or https://validator.schema.org (paste the page's source).
- RSS feed for news readers: `news/feed.xml` (linked on the News page).
- Google Search Console: submit `https://nihiramusic.in/sitemap.xml` once (steps in `docs/M5-DOMAIN-CUTOVER.md`, section 3). Afterwards Google re-reads it by itself. Check "Pages → Not found (404)" now and then; add old addresses it lists to `data/redirects.json`.

## 5d. Speed check (do this after every larger change)

1. Open the live site in Chrome → right click → **Inspect** → **Lighthouse** → *Mobile* → **Analyze page load** (Home, Playback, Events).
2. Aim for 90+ in all four scores. Write the numbers and the three biggest "Opportunities" down: they are the input for the performance round.
3. First check **Actions → Localize images** has been run (no `assets.zyrosite.com` addresses left in `data/images.json`): the hero, About photo and logo then load from the same server.

## 6. Privacy notes and legal pages

- The Imprint & Privacy Policy and the Terms of Use live in `data/legal.json` (updated 2026-11-01 for
  Nihiramusic Entertainment LLP; previous texts in `docs/legal/`, review notes in
  `docs/legal/LEGAL-REVIEW-2026-11.md`). Facts such as address or phone may be updated; change the wording
  only after legal advice. If the website gets a newsletter, a form, further analytics or a shop, the privacy policy
  must be updated first.

- No cookies, no forms. Visitor counting uses GoatCounter (script in the `<head>` of every `*.html` page; stats at https://nihiramusic.goatcounter.com). It sets no cookies; the privacy policy (`data/legal.json`, section 5) describes it. A new page must get the same two-line script copied from an existing page.
- Fonts are stored in `assets/fonts/` (no request to Google).
- The calendar buttons contact Google/Apple/Microsoft only when a visitor clicks them.
- YouTube videos only load after a visitor clicks play, from `youtube-nocookie.com`. Thumbnails come from `assets/img/yt/` once the sync or `localize_assets.py` has copied them; until then from YouTube's image server (no cookies).

More background and open questions: `docs/ROADMAP.md`. Changes per milestone: `docs/CHANGELOG.md`.
