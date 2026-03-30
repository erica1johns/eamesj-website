# How to Deploy EamesJ.com for Free

## Option 1: Netlify (Easiest — recommended)

1. Go to https://app.netlify.com and sign up (free)
2. Drag and drop the entire `eamesj-website` folder onto the Netlify dashboard
3. Your site is live instantly at a random URL like `random-name.netlify.app`
4. To use your custom domain (eamesj.com):
   - Go to Site Settings > Domain Management > Add custom domain
   - Add `eamesj.com`
   - Netlify will give you DNS settings — update them at your domain registrar
   - Free SSL is automatic

## Option 2: GitHub Pages (Free, version controlled)

1. Create a GitHub account at https://github.com
2. Create a new repository called `eamesj.github.io` (or any name)
3. Upload all files from the `eamesj-website` folder
4. Go to Settings > Pages > select "main" branch > Save
5. Your site is live at `yourusername.github.io/repo-name`
6. To use a custom domain, add a CNAME file with `eamesj.com` in it

## Option 3: Cloudflare Pages (Free, fast)

1. Go to https://pages.cloudflare.com
2. Connect your GitHub repo or upload directly
3. Set build output to `/` (root)
4. Deploy — free SSL and CDN included

## Updating Your Site

- Replace placeholder images in the `images/` folder with your actual photos
- Edit the HTML files directly to update text, add new content, etc.
- Replace `#` links with your actual YouTube, SoundCloud, Instagram, etc. URLs
- Replace `#` links on shop products with your actual Amazon affiliate links

## File Structure

```
eamesj-website/
  index.html      — Home page
  about.html      — About page
  shop.html       — Shop / gear recommendations
  content.html    — DJ sets, videos, music portfolio
  styles.css      — All shared styles
  main.js         — Navigation, animations, filters
  images/         — Your brand images
  DEPLOY.md       — This file
```
