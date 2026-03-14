# Corkboard Website

Static website for Corkboard - a hyperlocal events discovery app.

## Files Included

- `index.html` - Main landing page
- `privacy.html` - Privacy policy (App Store requirement)
- `terms.html` - Terms of service (App Store requirement)
- `support.html` - Support page with FAQ (App Store requirement)

## Analytics

Plausible Analytics is already installed and configured on all pages.

## Deployment to Cloudflare Pages

### Option 1: GitHub Web Interface (No local Git needed)

1. **Create GitHub Repository**
   - Go to github.com (use personal account)
   - Click "New repository"
   - Name: `corkboard-website`
   - Visibility: Public
   - Check "Add a README file"
   - Click "Create repository"

2. **Upload Files**
   - In your repo, click "Add file" → "Upload files"
   - Drag all 4 HTML files into the browser
   - Commit message: "Initial website files"
   - Click "Commit changes"

3. **Connect to Cloudflare Pages**
   - Go to Cloudflare Pages dashboard
   - Click "Create a project"
   - Select "Connect to Git"
   - Choose GitHub → Authorize Cloudflare
   - Select `corkboard-website` repository
   - Build settings:
     - Framework preset: None
     - Build command: (leave empty)
     - Build output directory: `/`
   - Click "Save and Deploy"

4. **Custom Domain**
   - In Cloudflare Pages project settings
   - Go to "Custom domains"
   - Add `trycorkboard.com`
   - DNS will automatically configure

### Option 2: Local Git Setup (if on personal computer)

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/corkboard-website.git
cd corkboard-website

# Add files (they're already here)
git add .
git commit -m "Initial commit"
git push origin main
```

Then follow step 3 from Option 1 to connect to Cloudflare Pages.

## Editing Files

### Via GitHub Web Interface (Easiest)

1. Go to your GitHub repo
2. Click on the file you want to edit (e.g., `index.html`)
3. Click the pencil icon (Edit this file)
4. Make your changes
5. Scroll down → Commit changes
6. Cloudflare automatically deploys the update

### Via GitHub Codespaces (Browser-based VS Code)

1. In your GitHub repo, click green "Code" button
2. Click "Codespaces" tab
3. Click "Create codespace on main"
4. Edit files in browser-based VS Code
5. Commit and push:
   ```bash
   git add .
   git commit -m "Update content"
   git push
   ```

## Updating App Store Link

When your app is approved, update the download button:

1. Open `index.html`
2. Find this line:
   ```html
   <a href="#" class="cta-button" onclick="if(window.plausible) plausible('Download Click'); return true;">Coming Soon - App Store</a>
   ```
3. Replace `#` with your App Store URL:
   ```html
   <a href="https://apps.apple.com/app/idXXXXXXXX" class="cta-button" onclick="if(window.plausible) plausible('Download Click'); return true;">Download on App Store</a>
   ```
4. Change button text from "Coming Soon - App Store" to "Download on App Store"

## Tracking Setup

### Plausible Dashboard
- Go to plausible.io
- View analytics for trycorkboard.com
- Check page views, download button clicks

### Tracked Events
- `Download Click` - When someone clicks the App Store button

## File Structure

```
corkboard-website/
├── index.html          # Main landing page
├── privacy.html        # Privacy policy
├── terms.html          # Terms of service
├── support.html        # Support & FAQ
└── README.md          # This file
```

## Support

Questions? Email hello@trycorkboard.com

## License

© 2026 Corkboard. All rights reserved.
