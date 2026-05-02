# UNC Crochet Club Website

A simple, cute, and easy-to-maintain static website for the UNC Crochet Club.

## File structure

```
crochet-club/
├── index.html        ← Home page
├── basics.html       ← Crochet basics (videos + docs)
├── patterns.html     ← Past patterns archive
├── involved.html     ← Get involved (community links)
├── thankyou.html     ← Thank you / sponsors / exec team
├── style.css         ← Shared styles (nav, footer, pills)
├── home.css          ← Home page styles
├── inner.css         ← Inner page styles
└── assets/
    └── logo.png      ← Your club mascot logo
```

---

## Setup before pushing

1. **Add your logo**
   - Save your logo image as `logo.png`
   - Place it in the `assets/` folder

2. **Update Google Slides link** (home page)
   - Open `index.html`
   - Find the `<iframe id="slides-iframe">` tag
   - Replace the `src` with your Google Slides embed URL
   - To get your embed URL: open your slides → File → Share → Publish to web → Embed → copy the `src` from the iframe code

3. **Add your videos** (basics page)
   - Open `basics.html`
   - Find the `const videos = [...]` array near the bottom
   - Replace the `youtubeUrl` values with your real YouTube links

4. **Add your docs** (basics page)
   - In `basics.html`, find the `const docs = [...]` array
   - Replace the `url` values with your real Google Doc share links

5. **Add your patterns** (patterns page)
   - Open `patterns.html`
   - Find the `const semesters = [...]` array
   - Add your semester groups and pattern Google Doc links

6. **Update your sponsor** 
   - Search all files for `"add your sponsor here"` and replace with the real department name

7. **Update community links**
   - In `involved.html`, update the Discord and GroupMe `href` values with your real invite links

---

## How to push to GitHub

### First time setup

1. **Create a GitHub account** at https://github.com if you don't have one

2. **Create a new repository**
   - Go to https://github.com/new
   - Name it something like `crochet-club-website`
   - Set it to **Public**
   - Do NOT check "Add a README" (you already have one)
   - Click **Create repository**

3. **Install Git** (if you don't have it)
   - Mac: run `git --version` in Terminal — if not installed, it'll prompt you
   - Windows: download from https://git-scm.com

4. **Push your files** — open Terminal (Mac) or Git Bash (Windows), navigate to your project folder, then run:

```bash
cd path/to/crochet-club

git init
git add .
git commit -m "Initial website build"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/crochet-club-website.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username and `crochet-club-website` with whatever you named your repo.

---

### Enable GitHub Pages (free hosting!)

1. Go to your repository on GitHub
2. Click **Settings** → **Pages** (in the left sidebar)
3. Under "Source", select **main** branch and **/ (root)** folder
4. Click **Save**
5. Wait ~1 minute, then your site will be live at:
   `https://YOUR-USERNAME.github.io/crochet-club-website/`

---

### Making updates later

Any time you change a file:

```bash
git add .
git commit -m "describe what you changed"
git push
```

GitHub Pages will automatically update within a minute or two.

---

## Updating the Google Slides embed (on the live site)

The home page has a built-in "Edit slides link" button visible in the browser. Click it, paste your new Google Slides URL, and hit Update — it'll swap the embed without touching any code.

For a permanent update, also paste your embed URL into `index.html` directly so it stays after the next push.
