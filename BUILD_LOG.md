# Varenix Website — Build Log

Company: Varenix Tech Private Limited
Repo: varenix-tech-private-limited (public)
Live site: https://varenix.netlify.app/ (Netlify free, public, no login)

## Current State (17 December 2026)

- Ten pages as direct tabs on desktop, inside a hamburger menu
  on mobile and tablet, Contact Us last:
  Home, Who We Are, What We Do, Permanent Recruitment,
  Contract Staffing, RPO, Industries We Serve, How We Work, Insights, Contact Us.
  Each tab loads its own page with the full content and details.
- Home is the brief overview landing page: hero, service strip,
  video, Who We Are, the dark What We Do explorer (Permanent
  Recruitment / Contract Staffing / RPO pills), Talent Focus,
  How We Work, Why Varenix, Insights, employer/candidate panels,
  Contact Us with the enquiry form, and FAQ — all scrolling on Home.
- Services: Permanent Recruitment, Contract Staffing, and RPO only.
- Talent Focus role cards carry no numbering.
- Home video is a half-width component aligned to the right, with
  its heading, supporting copy, and button aligned on the left;
  on narrow screens the copy stacks above the video.
- Headings and labels follow Title Case consistently; body
  sentences and FAQ questions keep normal sentence case.
- Responsive navigation and alignment per device: desktop keeps
  the light header and one-row pill tabs; mobile and tablet use a
  slim sticky deep-navy header (white brand left, hamburger right,
  teal accent edge) opening a navy panel with only the ten tabs as
  full-width rows, Contact Us last — no contact buttons in the menu.
  No sideways scrolling.
- Industries We Serve sliding tiles on Home only (12 industries, original illustrations, no watermark/copyrighted imagery); Industries We Serve page manually scrolled with full details and key skills. Leadership details not included yet.
- Contact details everywhere (Home and Contact Us enquiry forms,
  Contact Us page, footer, form notes and email fallbacks):
  Varenix Tech Private Limited, Hyderabad, Telangana, India,
  info@varenix.com, +91 76749 33922, +91 77022 33112.
  Email and both numbers are tappable links.
- Home-page video, poster, and photos are embedded in the single
  `index.html` (about 2.9 MB), so the file plays locally on its own
  and needs no assets folder on Netlify.
- Enquiry form: Netlify Form `varenix-enquiry` with honeypot spam
  protection, plus copy/download and email-app fallbacks addressed
  to info@varenix.com. The same form appears on Home and Contact Us.

## Tech Used

- Single self-contained static site: HTML + CSS + JavaScript in one
  file (`index.html`). No framework, no build step, no server, no
  database, no login, no stored data.
- System font stack only — no third-party scripts, fonts, or trackers.
- Content Security Policy (meta tag) confines the page to its own
  content; form posts are allowed only to the site itself for
  Netlify Forms.
- Netlify hosting deploys from the repo's `main` branch: publish
  directory `.`, no build command (see `netlify.toml`).

## Security Notes (Honest Limits)

- Static site with no server, database, or login, so there is very
  little for an attacker to breach or deface.
- No website can be guaranteed 100% unhackable or impossible to take
  offline. Remaining layers are account/hosting security: strong
  password + MFA on the GitHub and Netlify accounts, and host
  CDN/DDoS protection.
- No watermarks, third-party references, copyright, trademark,
  credit, or ownership claims on the site or in its media metadata.

## Remaining Steps

1. Upload the current `index.html`, `README.md`, and `BUILD_LOG.md`
   to the repo root; Netlify redeploys automatically. Confirm the
   live site shows the current Home landing page, the ten tabs,
   and the current contacts, on desktop and on a phone.
2. In Netlify, change the form email notification to
   info@varenix.com (Forms → Form notifications) and confirm it
   from that inbox — until then, submissions are stored in Netlify
   but may not be emailed to the current address.
3. Submit one test enquiry on the live site and confirm it arrives
   at info@varenix.com.
4. Add the custom domain in Netlify (Domain management), point DNS
   at the registrar to Netlify as instructed there, and confirm
   HTTPS (SSL) is provisioned.
5. Keep the repo as the single source of truth: every site change
   goes through the repo, then Netlify redeploys.
