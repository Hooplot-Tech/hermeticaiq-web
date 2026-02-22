# HermeticaIQ — Website

Global Financial Research & Intelligence. Powered by IQPulse.

## Project Structure

```
hermeticaiq/
├── index.html              # Homepage
├── 404.html                # Custom 404 page
├── css/
│   ├── style.css           # Global stylesheet (all pages)
│   └── pages.css           # Subpage-specific styles
├── js/
│   └── main.js             # Navigation, animations, mobile menu
├── assets/
│   └── favicon.svg         # Site favicon
├── pages/
│   ├── about.html          # Company story, team, values
│   ├── services.html       # Full research services breakdown
│   ├── iqpulse.html        # IQPulse platform deep-dive
│   ├── insights.html       # Blog / thought leadership
│   ├── contact.html        # Contact form + office details
│   ├── careers.html        # Open positions
│   └── privacy.html        # Privacy policy (GDPR/CCPA)
├── vercel.json             # Vercel deployment + clean URL redirects
├── package.json            # Project metadata
└── README.md
```

## Pages

| Page | URL | Description |
|------|-----|-------------|
| Homepage | `/` | Hero, panels, services, IQPulse, coverage, methodology |
| About | `/about` | Company story, values, team, timeline, offices |
| Services | `/services` | Field research, landscape studies, custom research |
| IQPulse | `/iqpulse` | Platform capabilities, 8 modules, tech stack |
| Insights | `/insights` | Blog, research reports, thought leadership |
| Contact | `/contact` | Contact form, office directory, email addresses |
| Careers | `/careers` | Open roles, culture, benefits |
| Privacy | `/privacy` | Full GDPR/CCPA privacy policy |
| 404 | (auto) | Custom not-found page |

## Deploy to Vercel

### Via CLI (fastest)
```bash
npm i -g vercel
cd hermeticaiq
vercel
```

### Via GitHub
1. Push to GitHub
2. Import at https://vercel.com/new
3. Deploy — Vercel auto-detects from `vercel.json`

## Custom Domain

After deploying:
1. Project Settings → Domains → Add `hermeticaiq.com`
2. DNS: A record → `76.76.21.21`, CNAME `www` → `cname.vercel-dns.com`

## Clean URLs

Vercel redirects are configured so `/about` → `/pages/about.html`, etc.

## Stack

- Pure HTML/CSS/JS — no build step
- Google Fonts: DM Serif Display, Outfit, JetBrains Mono
- Mobile-responsive with hamburger menu
- Ready for CMS integration

## Brand

- **Company:** HermeticaIQ
- **Platform:** IQPulse
- **Primary:** Navy #0A1628, Gold #C8A24E
- **Platform accent:** Blue #2563EB, Cyan #0891B2
