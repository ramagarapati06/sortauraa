# 🌸 Sortaura — GitHub Pages Deployment Guide
### Step-by-step for beginners on Mac (or any OS)

---

## What you'll need
- A free [GitHub account](https://github.com) (takes 2 minutes to sign up)
- The three project files:
  - `index.html`
  - `style.css`
  - `script.js`

---

## Step 1 — Create a GitHub repository

1. Go to [github.com](https://github.com) and log in.
2. Click the **green "New"** button (top-left, next to "Repositories"), or go to [github.com/new](https://github.com/new).
3. Fill in:
   - **Repository name:** `sortaura` *(all lowercase, no spaces)*
   - **Description:** `A beautiful sorting visualizer` *(optional)*
   - Set it to **Public**
   - ✅ Check **"Add a README file"**
4. Click **"Create repository"**.

---

## Step 2 — Upload your files

1. Inside your new repository, click **"Add file" → "Upload files"**.
2. Drag and drop all three files into the upload area:
   - `index.html`
   - `style.css`
   - `script.js`
3. At the bottom, make sure it says **"Commit directly to the `main` branch"**.
4. Click **"Commit changes"**.

Your repository should now look like this:
```
sortaura/
├── index.html
├── style.css
├── script.js
└── README.md
```

---

## Step 3 — Enable GitHub Pages

1. In your repository, click **"Settings"** (top tab, gear icon).
2. In the left sidebar, click **"Pages"**.
3. Under **"Branch"**, click the dropdown that says `None` and select **`main`**.
4. Make sure the folder shows **`/ (root)`**.
5. Click **"Save"**.

---

## Step 4 — Wait ~60 seconds ⏱

GitHub needs a moment to build and publish your site.

After about 60 seconds, refresh the Settings → Pages page.

You'll see a banner that says:

> 🎉 **Your site is live at `https://YOUR-USERNAME.github.io/sortaura/`**

Click that link — your Sortaura app is live on the internet!

---

## Step 5 — Share it!

Your public URL will always be:
```
https://YOUR-USERNAME.github.io/sortaura/
```

Replace `YOUR-USERNAME` with your actual GitHub username.

---

## 🔄 How to update your site later

Whenever you change any file:

1. Go to your repository on GitHub.
2. Click the file you want to update (e.g., `script.js`).
3. Click the **pencil icon (✏️)** to edit.
4. Make your changes and click **"Commit changes"**.
5. GitHub Pages automatically rebuilds — your live site updates in ~30 seconds.

---

## 🛠 Optional: Use VS Code + Git (for developers)

If you'd prefer to work locally and push changes via Terminal:

```bash
# 1. Clone your repo
git clone https://github.com/YOUR-USERNAME/sortaura.git
cd sortaura

# 2. Replace the files with your Sortaura files, then:
git add .
git commit -m "Add Sortaura sorting visualizer"
git push origin main
```

GitHub Pages will auto-deploy on every push to `main`.

---

## ✅ Checklist

- [ ] Created GitHub account
- [ ] Created `sortaura` repository (Public)
- [ ] Uploaded `index.html`, `style.css`, `script.js`
- [ ] Enabled GitHub Pages (Settings → Pages → Branch: main)
- [ ] Waited ~60 seconds
- [ ] Visited your live URL 🎉

---

*Made with ♡ — Sortaura by you!*
