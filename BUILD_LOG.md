# Varenix Website — Build Log

Date built: 7 December 2026
Company: Varenix Tech Private Limited
Repo: varenix-tech-private-limited

## 1. What was requested

Build the Varenix Tech Private Limited website, using a US staffing
site as a structural reference, but with a different look and layout. Brand source was the Varenix logo / brand sheet:
9 logo concepts, services, brand colours, and the story behind the name.

## 2. Tech used

- Single self-contained static site: HTML + CSS + JavaScript in one file
  (`index.html`). No framework, no build step, no server, no database,
  no login, no stored data.
- System font stack only — no Google Fonts, no third-party scripts,
  fonts, or trackers.
- Content Security Policy (meta tag): page is confined to its own files.
  Form posts are allowed only to the site itself (for Netlify Forms).
- Netlify Forms for the enquiry form (form name: `varenix-enquiry`),
  with a honeypot field (`bot-field`) for spam protection.
- All photos are embedded in the file, so the site has no external
  image dependencies.

## 3. What was built

- Hero, Who We Are, Services, Talent Focus, Our Process, Insights,
  FAQs, Contact, and Footer — following the reference site's structure
  (hero → services → why choose us → insights → contact) with a
  different light, angular, navy-and-teal layout.
- Services explorer: Permanent Recruitment, Contract Staffing, MSP,
  RPO. Each service is a clickable row that opens its panel.
- Talent-focus areas (Software Engineering, Cloud & DevOps, Data & AI,
  and others): each title is clickable and expands in place with
  details and a hiring link.
- Five-step hiring process.
- Enquiry builder: fills in name, company, email, phone, service,
  timeline, roles, and message; builds a hiring brief that can be
  copied or downloaded.
- Contact section and footer: Anil Kumar and Anand, both listed with
  anilwords@gmail.com and +91 77022 33112 (temporary shared details —
  update when final details are confirmed).

## 4. Changes made during the build

1. Initial build — staffing-site structure, Varenix branding, 4 services.
2. Security hardening — removed all external scripts/fonts/trackers;
   strict CSP; no server-side submission; enquiry form builds the
   brief locally only; all service/insight content renders even with
   JavaScript disabled; broken images fall back to readable text.
3. Mobile fix — tightened alignment at mobile widths (390 px checked,
   no overflow/clipping); smaller headline, full-width stacked buttons,
   aligned service tabs/cards, anchor links no longer hidden under
   the sticky header, form fields sized to stop iOS zoom.
4. Removed the 01, 02, 03 numbering — services and talent areas are
   now clickable links that expand/open their content.
5. Contact details added — Anil Kumar, anilwords@gmail.com,
   +91 77022 33112; contacts named Anil Kumar and Anand.
6. Same email/phone applied to Anand as a temporary measure.
7. Enquiry delivery — first as an email-app handoff (mailto to
   anilwords@gmail.com), then rewired to Netlify Forms so enquiries
   are delivered automatically once hosted on Netlify. The email-app
   fallback is kept for failed submissions.
8. Clean-up — no watermarks, no mention of any other company or tool
   anywhere visible on the site, in the footer, title, or photo text.
   Hidden references removed too: source comments, and embedded photo
   metadata (EXIF/XMP/IPTC and a colour-profile copyright string).
   The only remaining invisible name is the Netlify form attribute
   required for form delivery; visitors never see it.
9. Copyright clean-up — footer copyright line removed; no copyright,
   trademark, credit, or ownership claim remains on the page or in
   any photo metadata.

## 5. Security notes (honest limits)

- The site is static with no server, database, or login, so there is
  very little for an attacker to breach or deface.
- It is not shared publicly yet; it lives only in this repo until
  deployed.
- No website can be guaranteed 100% unhackable or impossible to take
  offline. The remaining layers are account/hosting security: strong
  password + MFA on the GitHub and Netlify accounts, and CDN/DDoS
  protection from the host once live.
- Removing copyright notices from the site does not by itself stop
  someone elsewhere from making a false ownership claim; that is a
  legal matter, separate from the site.

## 6. Next steps to go live

1. Create the GitHub repo (see section 7 — the repo could not be
   created automatically; it must be created on github.com first).
2. Push this code to that repo (all files in this folder).
3. Deploy on Netlify from the GitHub repo (see README.md).
4. In Netlify, enable Forms → Form notifications → email notification
   to anilwords@gmail.com, otherwise submissions are stored in
   Netlify but not emailed.
5. Submit one test enquiry on the live site and confirm it arrives
   at anilwords@gmail.com.
6. Add the custom domain in Netlify (Site settings → Domain
   management → Add a domain).
7. At the domain registrar, point the domain to Netlify:
   - For the apex domain, add the A record Netlify shows, or use
     Netlify DNS.
   - For `www`, add the CNAME record Netlify shows.
   - Wait for DNS to propagate, then confirm Netlify shows HTTPS
     (SSL certificate provisioned automatically).
8. Check the live site on desktop and mobile: layout, clickable
   service/talent panels, enquiry form, and contact links
   (mailto:anilwords@gmail.com, tel:+917702233112).
9. Replace the temporary contact details with final ones for Anil
   Kumar and Anand (email, phone, address if wanted), and update
   the site and repo.
10. Keep the repo as the single source of truth: every site change
    goes through the repo, then Netlify redeploys automatically.

## 7. GitHub repo setup note (7 Dec 2026)

The repo could not be created automatically from the connected GitHub
account (balavanthulashirisha333): the create-repository call returned
`403 Resource not accessible by integration`. The account is new and the
app installation does not grant repo creation.

To finish step 1 above, create the repo manually on github.com:

- Owner: balavanthulashirisha333
- Name: `varenix-tech-private-limited`
- Visibility: Public (open for now, as requested)
- Do NOT initialise with a README, .gitignore, or licence — leave it
  empty, so the push below is the first commit.
- After creating it, make sure the connected GitHub app has access to it
  (GitHub → Settings → Applications → Repository access),
  then push the files in this folder to the `main` branch.
