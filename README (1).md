# Varenix Tech Private Limited

Corporate website for Varenix Tech Private Limited — staffing and recruitment.

Tagline: Connecting Talent. Powering Technology.

Live site: https://varenix.netlify.app/
Domain: varenixtech.com

## Services

- Fulltime (Permanent) Recruitment
- Contingent (Contract) Staffing
- RPO (Recruitment Process Outsourcing)
- Executive (Leadership) Hiring
- TA / Workforce Advisory

## Contact

- Varenix Tech Private Limited
- Hyderabad, Telangana, India
- info@varenixtech.com
- +91 76749 33922
- +91 77022 33112
- varenixtech.com

## Pages

Eight main pages, shown as direct tabs on desktop and inside a hamburger
menu on mobile and tablet, Contact Us last:
Home, Who We Are, What We Do, Industries We Serve, How We Work,
Insights, Careers, Contact Us. The five services are tabs inside the
What We Do parent page; clicking a service tab shows that service's
full content there. Service links from Home and the footer open
What We Do at the right tab. Who We Are has the same tab
  structure (About Varenix / What Defines Us / Our Leadership), and
  Home What We Do and both detail pages present tabs as
  compact navy outline cards
  in a two-column grid with teal arrow circles, last card full
  width, selected card teal. Who We Are has the same tab
structure (About Varenix / What Defines Us / Our Leadership), and
Home What We Do and both detail pages present their tabs as
compact navy outline cards in a two-column grid with teal arrow circles, last card full
width, selected card teal — the Home service-card uniformity.

Home is the brief overview landing page with Explore Our Services,
the initial About Varenix section (the repeating hero checkmark
service list and service strip were removed), the What We Do
five-service card section
with a three-box trust bar (40+ years collective industry experience,
12 industries, 5 hiring models), Industries We Serve sliding tiles,
How We Work, Why Varenix (Permanent, Contract, Contract to Hire, RPO),
Insights, employer/candidate panels, Contact Us with the enquiry form,
and FAQ. Teams in Action and Talent Focus are removed.

Who We Are has About Varenix, What Defines Us, and Our Leadership
section tabs with content from the company content document.

Industries We Serve uses real watermark-free photos and the same
slideshow on Home and on the Industries page. Home tiles show exactly
three skills, stacked one below the other; Industries page slides are
wider and detailed, with all six key skills per industry. Both
slideshows loop seamlessly: after the last slide the first
follows in the same direction with uniform size, gap and step —
no rewind back to the start — and Previous on the first slide
wraps backward to the last the same way.

Careers sits between Insights and Contact Us, with a candidate form
and a confidentiality notice: candidate data is stored with
confidentiality in accordance with applicable government norms.

Headings and labels follow Title Case; body sentences keep normal
sentence case.

## Responsive Layout

- Desktop: brand with one-row pill tabs.
- Mobile and tablet: slim sticky deep-navy header with the white
  brand on the left and a hamburger button on the right. The hamburger
  opens a navy panel with only the tabs as full-width rows,
  Contact Us last — no contact buttons in the menu; contact details
  stay on the Contact Us page, Home contact section, and footer.

## Files

- `index.html` — the whole website in one self-contained file (about
  2.7 MB). No build step. No third-party scripts, fonts, or trackers.
  Photos are embedded, so it also works when opened locally as a
  single file.
- `netlify.toml` — Netlify hosting settings. Publish directory is the
  repo root, no build command.
- `BUILD_LOG.md` — build log: what was built, tech used, decisions,
  and remaining steps.

## Run Locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Forms

The enquiry form is a Netlify Form named `varenix-enquiry`. It appears
on the Home page and on the Contact Us page, with the same form name
and fields. The Careers page has its own candidate form.

- Submissions are stored in Netlify under Forms.
- For email delivery, set in Netlify: Site settings → Forms → Form
  notifications → Email notification → info@varenixtech.com, and confirm
  the notification from that inbox.
- If automatic submission fails, the site falls back to opening the
  visitor's email app addressed to info@varenixtech.com, with the enquiry
  pre-filled. Copy / download of the enquiry brief is also kept.

## Deploy / Update on Netlify

Netlify deploys from this repo's `main` branch. To update the live
site, replace `index.html` (and `README.md` / `BUILD_LOG.md` when they
change) in the repo root and commit — Netlify redeploys automatically.
Build command: empty. Publish directory: `.`

## Remaining Steps

1. Upload the current `index.html`, `README.md`, and `BUILD_LOG.md`
   to the repo root and confirm the Netlify deploy succeeds.
2. Change the Netlify form email notification to info@varenixtech.com
   and confirm it from that inbox.
3. Submit one test enquiry and one test Careers submission on the
   live site and confirm they arrive.
4. Add varenixtech.com in Netlify (Domain management), update DNS
   at the registrar, and confirm HTTPS is provisioned.
