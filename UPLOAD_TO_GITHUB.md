# How to Upload to GitHub

Follow these steps to upload your Circle Packing App to GitHub:

## Method 1: Using GitHub Web Interface (Easiest)

1. Go to [GitHub](https://github.com) and log in
2. Click the "+" icon in the top right corner → "New repository"
3. Name your repository (e.g., `circle-packing-app`)
4. Choose Public or Private
5. Click "Create repository"
6. On the new repository page, click "uploading an existing file"
7. Drag and drop the extracted files from the zip (index.html, README.md, .gitignore)
8. Click "Commit changes"

## Method 2: Using Git Command Line

1. Extract the zip file on your computer
2. Open terminal/command prompt in the extracted folder
3. Run these commands:

```bash
git init
git add .
git commit -m "Initial commit: Circle packing optimizer app"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
git push -u origin main
```

Replace `YOUR-USERNAME` and `YOUR-REPO-NAME` with your actual GitHub username and repository name.

## Enable GitHub Pages (Optional)

To make your app live on the web:

1. Go to your repository on GitHub
2. Click "Settings" → "Pages" (in the left sidebar)
3. Under "Source", select your main branch
4. Click "Save"
5. Your app will be live at: `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME`

The app will be accessible within a few minutes!
