# Varenix Website — Build Log

Company: Varenix Tech Private Limited
Repo: varenix-tech-private-limited (public)
Live site: https://varenix.netlify.app/ (Netlify free, public, no login)
Domain: varenixtech.com

## Current State (19 December 2026)

- Eight main pages as direct tabs on desktop, inside a hamburger menu
  on mobile and tablet, Contact Us last:
  Home, Who We Are, What We Do, Industries We Serve, How We Work,
  Insights, Careers, Contact Us. The five services are tabs inside
  the What We Do parent page; clicking a tab shows that service's
  full content in place, and Home/footer service links open
  What We Do at the right tab. Who We Are has the same tab
  structure (About Varenix / What Defines Us / Our Leadership), and
  Home What We Do and both detail pages present tabs as
  compact navy outline cards
  in a two-column grid with teal arrow circles, last card full
  width, selected card teal.
- Services (five): Fulltime (Permanent) Recruitment, Contingent
  (Contract) Staffing, RPO (Recruitment Process Outsourcing),
  Executive (Leadership) Hiring, TA / Workforce Advisory — shown
  in the Home What We Do section, What We Do service tabs, forms,
  and footer. Explore Our Services is back in the hero and About. The
  repeating hero checkmark service list and service strip were
  removed from Home; services appear in the Home What We Do section.
- Home About Varenix is restored to the initial "Your Talent Partner
  in Technology" version, with a three-box trust bar: 40+ years
  collective industry experience, 12 industries, 5 hiring models.
  Teams in Action and Talent Focus are removed from Home.
- Why Varenix on Home names Permanent, Contract, Contract to Hire,
  and RPO.
- Who We Are has About Varenix, What Defines Us, and Our Leadership
  section tabs, with content from the company content document,
  including both co-founders. Prior-employer and removed-service
  references are omitted from the leadership bios.
- Industries We Serve: real watermark-free photos embedded in the
  single file; same slideshow on Home and the Industries page. Home
  tiles show exactly three skills stacked one below the other;
  Industries slides are wider/detailed with all six key skills.
  Both slideshows loop seamlessly after the last slide into
  the first, uniform size/gap/step, no rewind.
- Careers tab between Insights and Contact Us, with a candidate form
  and confidentiality notice (candidate data stored with
  confidentiality in accordance with applicable government norms).
- varenixtech.com is shown in contact/footer and as the canonical
  domain.
- Contact details: Varenix Tech Private Limited, Hyderabad,
  Telangana, India, info@varenixtech.com, +91 76749 33922,
  +91 77022 33112. Email and both numbers are tappable links.
- Headings and labels follow Title Case; body sentences and FAQ
  questions keep normal sentence case.
- Responsive navigation: desktop light header with one-row pill
  tabs; mobile/tablet slim sticky deep-navy header (white brand,
  hamburger) opening a navy panel with only the tabs, Contact Us
  last, no contact buttons in the menu. No page-level sideways
  scrolling; the Home industries track slides sideways by design.
- Enquiry form: Netlify Form `varenix-enquiry` with honeypot spam
  protection, plus copy/download and email-app fallbacks addressed
  to info@varenixtech.com. Careers has its own candidate form.

## Tech Used

- Single self-contained static site: HTML + CSS + JavaScript in one
  file (`index.html`, about 2.7 MB). No framework, no build step, no
  server, no database, no login.
- System font stack only — no third-party scripts, fonts, or trackers.
- Content Security Policy (meta tag) confines the page to its own
  content; form posts are allowed only to the site itself for
  Netlify Forms.
- Netlify hosting deploys from the repo's `main` branch: publish
  directory `.`, no build command (see `netlify.toml`).

## Security Notes (Honest Limits)

- Static site with no server, database, or login, so there is very
  little for an attacker to breach or deface. Form submissions are
  stored by Netlify Forms; candidate data confidentiality also
  depends on who has access to the Netlify account and form
  notifications — keep that access limited.
- No website can be guaranteed 100% unhackable or impossible to take
  offline. Remaining layers are account/hosting security: strong
  password + MFA on the GitHub and Netlify accounts, and host
  CDN/DDoS protection.
- No watermarks, third-party references, copyright, trademark,
  credit, or ownership claims on the site or in its media metadata.

## Remaining Steps

1. Upload the current `index.html`, `README.md`, and `BUILD_LOG.md`
   to the repo root; Netlify redeploys automatically. Confirm the
   live site shows the current version on desktop and on a phone.
2. In Netlify, change the form email notification to
   info@varenixtech.com (Forms → Form notifications) and confirm it
   from that inbox.
3. Submit one test enquiry and one test Careers submission on the
   live site and confirm they arrive.
4. Add varenixtech.com in Netlify (Domain management), point DNS at
   the registrar to Netlify as instructed there, and confirm HTTPS
   (SSL) is provisioned.
5. Keep the repo as the single source of truth: every site change
   goes through the repo, then Netlify redeploys.

## Update — Dec 27, 2026

- Home only: removed the first Explore Our Services button beside
  Talk to Our Team; trust bar now 40+ Years of Collective Industry
  Experience / 150,000+ Candidate Network / PAN India Deployment
  Across Sectors; Home What We Do labels shortened (Fulltime
  Recruitment, Contract Staffing, RPO, Executive Search, Workforce
  Advisory), "Open ..." panel links removed, smaller Home buttons;
  Why Varenix reverted to the previous draft; Insights added GCCs
  and Contingent Staffing cards. Detailed pages unchanged by this
  Home pass.
- Who We Are details: tab buttons shrunk into one left/center/right
  line; trust-bar boxes changed to white background (Home trust bar
  stays navy); What Defines Us replaced with the supplied Vision /
  Mission / Core Values navy panel; Our Leadership boxes aligned
  uniformly (equal size side by side, stacked on mobile).
- Exported the updated single-file site as index.html with embedded
  photos; no separate assets folder needed.
- Removed the "Each Industry, in Detail" heading from the
  Industries We Serve details screen; slides and controls unchanged.
- Insights detailed page now also contains the Home GCCs and
  Contingent Staffing cards with working Read More expansion.
- Unified small button sizes across Home and all detailed pages
  (CTAs, tab cards, slideshow arrows, Read More links, menu and FAQ
  toggles); layouts unchanged.
- Site-wide alignment pass: shared edges, uniform box grids,
  bottom-aligned card buttons, equal-width Who We Are tabs,
  full-width FAQ boxes, uniform form field heights.
- Logo replaced with Concept 1 V symbol + wordmark everywhere
  (header, mobile navy header, footer, favicon); A highlighting
  removed so V dominates; everything else unchanged.
- Fixed mobile menu alignment regression from the alignment pass:
  desktop pill rule scoped to desktop; mobile tabs restored as
  uniform full-width rows.
- What We Do buttons: one line of five smaller buttons on Home and
  detail page, desktop and mobile; short button names on detail
  page, full formal names retained in panel headings.
- What Defines Us rebuilt in the shared tab-panel/white-card design
  to align with About Varenix and Our Leadership; wording unchanged.
- What Defines Us: Vision/Mission boxes removed, now plain
  paragraphs like other detail pages; Core Values unchanged.
- Who We Are trust bar now matches landing page (navy, 40+ / 150,000+ / PAN India).
- Three-line top section (breadcrumb/title/lede) removed from all detail screens.
- Home screen only: V logo matched to Karthik's banner (white left
  stroke, cyan swoosh right stroke); detail pages keep previous V.
- X in VARENIX wordmark no longer coloured; one solid colour everywhere.
- Who We Are / What We Do detail pages now light background matching
  Industries, Careers and other detail pages; Home dark section unchanged.
- Banner V logo now site-wide (header/footer/favicon, all pages);
  desktop navy tile removed so it aligns with mobile.
- Light-bg change for Who We Are / What We Do reverted to dark navy;
  light version parked in file for later.
- Light background restored for Who We Are / What We Do detail pages.
- Desktop header synced to mobile: deep navy, white logo/tabs, teal selected.
- What We Do / How We Work detail headings single line desktop+mobile.
  No other pages touched; fit-in-screen compaction not applied.
- All detail-page headings synced to one size, one line; What We Do
  inner-tab headings match parent size. Home unchanged.
- Detail-page type hierarchy: main headings largest, sub-headings
  below, body text below that; main/sub headings one line.
- Space-utilization pass Dec 29, 2026: Home and detail pages,
  one type scale main>sub>card>lede>body, tighter spacing,
  unified gaps/padding, phone card-heading size fixed.
  Pre-pass version kept separately.
- Header about double height, larger logo/wordmark and menu tab
  buttons; landing text executive search; How We Work heading
  A Clear Path from Brief to Onboard (Home and detail).
- Mobile menu repair after header enlargement: eight uniform
  full-width navy rows, label left, chevron right.
- Menu bar back to earlier slim height inside tall header banner;
  mobile dropdown rows back to earlier uniform height.
- Header banner height -15%; menu bar height and width +5%.
