# ChatSpheres Marketing Site

Marketing landing page for chatspheres.com - designed for AdSense approval.

## Files

- `index.html` - Main landing page with features, testimonials, CTAs
- `about.html` - About ChatSpheres
- `privacy.html` - Privacy Policy
- `terms.html` - Terms of Service
- `contact.html` - Contact page with form
- `ads.txt` - AdSense verification file
- `robots.txt` - SEO robots file
- `sitemap.xml` - SEO sitemap

## AdSense Requirements Met

✅ Substantial text content (not just images/videos)  
✅ Complete sentences and paragraphs  
✅ Clear navigation between pages  
✅ Privacy Policy  
✅ Terms of Service  
✅ Contact information  
✅ No redirects (this IS the main site)  
✅ Mobile responsive  
✅ ads.txt file with publisher ID  

## Deployment to GitHub & Netlify

### Step 1: Initialize Git Repository

```bash
cd /home/trenton/chatspheres-marketing
git init
git add .
git commit -m "Initial commit: ChatSpheres marketing site"
```

### Step 2: Create GitHub Repository

1. Go to https://github.com/new
2. Create a new repository named `chatspheres-marketing`
3. Keep it public or private (your choice)
4. Don't initialize with README (we already have one)

### Step 3: Push to GitHub

```bash
git remote add origin https://github.com/YOUR_USERNAME/chatspheres-marketing.git
git branch -M main
git push -u origin main
```

### Step 4: Deploy to Netlify

1. Go to https://app.netlify.com
2. Click "Add new site" → "Import an existing project"
3. Connect to GitHub and select `chatspheres-marketing`
4. Build settings:
   - Build command: (leave empty)
   - Publish directory: `.` or `/`
5. Click "Deploy site"

### Step 5: Configure Custom Domain

1. In Netlify, go to Site settings → Domain management
2. Click "Add custom domain"
3. Enter `chatspheres.com`
4. Follow Netlify's instructions to verify ownership

### Step 6: Update DNS Records

In your DNS provider (where chatspheres.com is registered):

1. **DELETE** the URL Redirect Record for `@` (the one redirecting to sphere.chatspheres.com)

2. **ADD** one of these:
   - **Option A (CNAME flattening):** If your DNS supports it:
     ```
     Type: CNAME
     Host: @ (or leave blank)
     Value: [your-site-name].netlify.app
     ```
   
   - **Option B (A Record):** If CNAME on root isn't supported:
     ```
     Type: A
     Host: @ (or leave blank)
     Value: 75.2.60.5
     ```
     (This is Netlify's load balancer IP)

3. **KEEP** all other records (sphere, api, control, livekit.sphere, www, etc.)

### Step 7: Enable HTTPS

Netlify automatically provisions SSL certificates. Wait a few minutes after DNS propagation.

## Architecture

```
chatspheres.com          → This marketing site (Netlify)
sphere.chatspheres.com   → Main app (existing Netlify site)
api.chatspheres.com      → API server
```

## AdSense Application

After deployment:

1. Wait for DNS to propagate (up to 48 hours)
2. Verify site is accessible at https://chatspheres.com
3. Go to https://www.google.com/adsense
4. Apply with chatspheres.com as your site
5. Add the AdSense verification code if requested

## Contact

Email: chatspheres.worldwide@mail.com
