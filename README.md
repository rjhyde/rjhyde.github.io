# Roby Hyde - Resume

Professional resume hosted on GitHub Pages.

## Setup Instructions

1. **Create a new GitHub repository**
   - Go to https://github.com/new
   - Name it: `resume` (or `robyhyde.github.io` for a user site)
   - Make it public
   - Don't initialize with README (we have files ready)

2. **Push these files to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial resume upload"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/resume.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to your repo Settings → Pages
   - Source: Deploy from a branch
   - Branch: `main` / `root`
   - Click Save

4. **Your resume will be live at:**
   - If repo is named `resume`: `https://YOUR_USERNAME.github.io/resume/`
   - If repo is named `YOUR_USERNAME.github.io`: `https://YOUR_USERNAME.github.io/`

## Custom Domain (Optional)

To use a custom domain like `resume.robyhyde.com`:

1. Add a `CNAME` file with your domain:
   ```
   resume.robyhyde.com
   ```

2. In your DNS provider, add a CNAME record:
   - Name: `resume`
   - Value: `YOUR_USERNAME.github.io`

3. In GitHub repo Settings → Pages → Custom domain, enter your domain

## Files Included

- `index.html` - Main resume page
- `styles.css` - Obvious design system styles
- `theme.js` - Light/dark mode support
- `README.md` - This file

## Features

- ✅ Black header with white text
- ✅ Electric orange accents (#ff6b35)
- ✅ TypeScript in technical skills
- ✅ Google Maps link for location
- ✅ Enterprise Solutions Architect role (Jan 2025 - Jan 2026)
- ✅ Corrected SailTime dates (2003-2008)
- ✅ Light/dark mode support
- ✅ Responsive design
- ✅ Professional typography (Inter font)

## Updating

To update your resume:
1. Edit `index.html`
2. Commit and push changes
3. GitHub Pages will automatically rebuild (takes 1-2 minutes)

---

**Last Updated:** February 2026
