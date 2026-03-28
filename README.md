# Cursor Enterprise — Interview Prep Site

A simple static website to study Cursor’s enterprise value proposition for sales interviews.

## What’s in this folder

| File | Purpose |
|------|---------|
| `index.html` | The full guide (content and structure) |
| `cheat-sheet.html` | One-page dense cheat sheet (print-friendly) |
| `styles.css` | Colors, fonts, layout for the full guide |
| `cheat-sheet.css` | Dense layout for the cheat sheet |
| `README.md` | This file — how to deploy |

There is no app to “run” locally unless you open `index.html` in a browser (double-click it).

## Deploy to GitHub Pages (start to finish)

### 1. Create a GitHub account

Go to [https://github.com/signup](https://github.com/signup) and register if you do not have an account.

### 2. Install Git on your Mac (once)

1. Open **Terminal** (Spotlight: type `Terminal`, press Enter).
2. Type `git --version` and press Enter.
   - If you see a version number, Git is installed — skip to step 3.
   - If macOS offers to install developer tools, accept and wait for the install to finish.

### 3. Create a new empty repository on GitHub

1. Log in to GitHub.
2. Click the **+** menu (top right) → **New repository**.
3. Name it something like `cursor-enterprise-interview` (any name is fine).
4. Choose **Public** (GitHub Pages on the free tier works well with public repos).
5. Do **not** add a README, `.gitignore`, or license (keeps the first push simple).
6. Click **Create repository**.

### 4. Upload this project from your Mac

In Terminal, run these commands **one block at a time**, replacing the placeholders:

- Replace `YOUR_USERNAME` with your GitHub username.
- Replace `YOUR_REPO` with your repository name.

```bash
cd "/Users/darendunkel/Documents/cursor-enterprise-interview-site"

git init
git branch -m main
git add index.html cheat-sheet.html styles.css cheat-sheet.css main.js README.md .nojekyll
git commit -m "Add enterprise interview prep site"

git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

GitHub may ask you to log in. If password push fails, use a **Personal Access Token** as the password:  
GitHub → **Settings** → **Developer settings** → **Personal access tokens** → create a token with `repo` scope.

### 5. Turn on GitHub Pages

1. On GitHub, open your repository.
2. Click **Settings** → **Pages** (left sidebar).
3. Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
4. **Branch**: select `main`, folder **/ (root)**, then **Save**.

After one or two minutes, your site will be at:

`https://YOUR_USERNAME.github.io/YOUR_REPO/`

(If you use a custom domain later, GitHub’s docs explain that separately.)

### 6. Update the site later

Edit `index.html` or `styles.css` on your computer, then:

```bash
cd "/Users/darendunkel/Documents/cursor-enterprise-interview-site"
git add -A
git commit -m "Update content"
git push
```

Changes appear on the live site within about a minute.

---

## Optional: GitHub Desktop

If you prefer buttons to Terminal, install [GitHub Desktop](https://desktop.github.com/), add this folder as a repository, publish to GitHub, then enable Pages as in step 5.
