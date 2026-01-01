# Professional Portfolio

**Live Site:** [Your domain here]

Clean, modern single-page portfolio built with HTML and TailwindCSS.

## About

Personal portfolio for Oleksiy Savytskyy — Full-stack developer transitioning to DevOps.

## Tech Stack

- **HTML5** — Semantic markup
- **TailwindCSS** (via CDN) — Utility-first styling
- **Vanilla JavaScript** — Mobile menu toggle
- **Cloudflare Pages** — Hosting & deployment

## Features

- ✅ Single-page design with smooth scroll
- ✅ Fully responsive (mobile-first)
- ✅ No build step required
- ✅ Fast load times
- ✅ Clean, maintainable code
- ✅ SEO optimized

## Local Development

No installation needed! Just open `index.html` in your browser.

```bash
# Option 1: Direct file open
open index.html

# Option 2: Simple HTTP server (if Python installed)
python -m http.server 8000

# Option 3: VS Code Live Server extension
# Right-click index.html → "Open with Live Server"
```

Visit `http://localhost:8000` in your browser.

## Deployment to Cloudflare Pages

### Method 1: GitHub Integration (Recommended)

1. **Create GitHub repository:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Professional portfolio"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
   git push -u origin main
   ```

2. **Connect to Cloudflare Pages:**
   - Log in to [Cloudflare Dashboard](https://dash.cloudflare.com/)
   - Go to **Workers & Pages** → **Create application** → **Pages**
   - Click **Connect to Git**
   - Select your `portfolio` repository
   - **Build settings:**
     - Framework preset: `None`
     - Build command: *(leave empty)*
     - Build output directory: `/` or `.`
   - Click **Save and Deploy**

3. **Auto-deployment:**
   - Every push to `main` branch auto-deploys
   - Build time: ~30 seconds (just file copying, no compilation)

### Method 2: Direct Upload (Quick Test)

1. Go to Cloudflare Pages dashboard
2. Click **Create a project** → **Direct Upload**
3. Drag and drop the entire `site/` folder
4. Site goes live immediately

### Custom Domain Setup

1. In Cloudflare Pages, go to **Custom domains**
2. Click **Set up a custom domain**
3. Enter your domain (e.g., `savytskyy.com`)
4. Follow DNS setup instructions (CNAME record)
5. Wait 5-10 minutes for DNS propagation

## Project Structure

```
site/
├── index.html          # Main single-page site
├── style.css           # Minimal custom CSS
├── README.md           # This file
└── (future: assets/)   # Images, favicon, CV
```

## Content Sections

1. **Hero** — Name, title, brief intro
2. **About** — Background, tech stack, education
3. **Projects** — Featured work (VR apps, games, prototypes)
4. **Contact** — Email, social links

## Updating Content

All content is in `index.html`. Key sections to edit:

- **Line 40-65:** Hero section (name, title, tagline)
- **Line 70-145:** About section (bio, skills, education)
- **Line 150-250:** Projects section (add/remove project cards)
- **Line 260-295:** Contact section (email, social links)

## Social Links

Update these placeholder URLs in `index.html`:

- GitHub: Line ~280
- LinkedIn: Line ~287

## Performance

- **Lighthouse Score:** ~98-100 (without images)
- **Load time:** < 1 second
- **Size:** ~15KB HTML + Tailwind CDN

## Future Enhancements

- Add sanitized CV download (`cv-public.pdf`)
- Add project screenshots/images
- Add favicon
- Add blog section
- Add dark mode toggle
- Migrate to Astro for component reusability (optional)

## License

Personal portfolio — all rights reserved.

## Contact

**Oleksiy Savytskyy**  
Email: oleksiy.savytskyy@gmail.com  
Website: https://savytskyy.com

---

Built with ❤️ and Tailwind CSS
