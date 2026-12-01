# Aishwarya M — Portfolio Website

A modern, professional personal portfolio website built with pure HTML, CSS and JavaScript. No frameworks or dependencies required.

## 🚀 How to Open Locally

Just double-click `index.html` — it opens directly in any browser.

## 🌐 Deploy to Netlify (Free)

1. Go to [netlify.com](https://netlify.com) and sign up / log in.
2. Click **"Add new site" → "Deploy manually"**.
3. Drag and drop the entire `portfolio` folder onto the Netlify page.
4. Done — your site is live with a public URL in under 30 seconds!

## 🌐 Deploy to Vercel (Free)

1. Go to [vercel.com](https://vercel.com) and sign up / log in.
2. Click **"Add New Project"**.
3. Choose **"Browse"** and upload this folder, or connect your GitHub repo.
4. Leave all settings as default and click **Deploy**.

## 📸 Adding Your Photo

Replace the initials placeholder in two spots:

1. **Hero section** – Find `<div class="avatar-inner">` and replace the `avatar-placeholder` div with:
   ```html
   <img src="your-photo.jpg" alt="Aishwarya M" style="width:100%;height:100%;object-fit:cover;" />
   ```

2. **About section** – Find `<div class="about-image-box">` and replace the contents with:
   ```html
   <img src="your-photo.jpg" alt="Aishwarya M" style="width:100%;height:100%;object-fit:cover;border-radius:20px;" />
   ```

## 📋 Sections

- **Hero** — Name, title, intro, CTA buttons, profile placeholder
- **About** — Bio, tags, language, stats
- **Skills** — 8 skill cards with icons
- **Projects** — Digital Door Lock & Smart Parking (IDT Projects)
- **Certifications** — AI certification from Simplilearn SkillUp
- **Education** — B.E., PUC, SSLC timeline
- **Contact** — Email, LinkedIn, phone button, contact form

## 🎨 Tech Used

- Pure HTML5, CSS3 (CSS Variables, Grid, Flexbox, Animations)
- Vanilla JavaScript (IntersectionObserver, smooth scroll)
- Google Fonts: Inter + JetBrains Mono
- Zero npm packages, zero build step
