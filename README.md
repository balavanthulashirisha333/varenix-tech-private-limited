Varenix Tech Private Limited
Corporate website for Varenix Tech Private Limited — staffing and recruitment.
Tagline: Connecting Talent. Powering Technology.
Live site: https://varenix.netlify.app/
Services
Permanent Recruitment
Contract Staffing
RPO (Recruitment Process Outsourcing)
Contact
Varenix Tech Private Limited
Hyderabad, Telangana, India
info@varenix.com
+91 76749 33922
+91 77022 33112
Pages
Ten pages, shown as direct tabs on desktop and inside a hamburger
menu on mobile and tablet, Contact Us last:
Home, Who We Are, What We Do, Permanent Recruitment, Contract Staffing,
RPO, Industries We Serve, How We Work, Insights, Contact Us.
Home is the brief overview: one scrolling landing page with the hero,
service strip, video, Who We Are, What We Do, Talent Focus, How We Work,
Why Varenix, Insights, employer/candidate panels, Contact Us with the
enquiry form, and FAQ. Each tab opens its own page with the full content
and details for that section.
The Home video is a half-width component aligned to the right, with its
content aligned on the left. Talent Focus role cards carry no numbering.
Headings and labels follow Title Case; body sentences keep normal
sentence case.
Home includes an Industries We Serve sliding-tile section (landing page only) covering 12 industries with original illustrations and brief content; the Industries We Serve page has each industry manually scrolled with full details and key skills. Leadership details are not included yet.
Responsive Layout
Desktop: brand with one-row pill tabs.
Mobile and tablet: slim sticky deep-navy header with the white
brand on the left and a hamburger button on the right. The hamburger
opens a navy panel with only the ten tabs as full-width rows,
Contact Us last — no contact buttons in the menu; contact details
stay on the Contact Us page, Home contact section, and footer.
Sections stack full-width on smaller screens with no sideways
scrolling.
Files
`index.html` — the whole website in one self-contained file (about
2.9 MB). No build step. No third-party scripts, fonts, or trackers.
Photos, video, and poster are embedded, so it also plays when opened
locally as a single file.
`netlify.toml` — Netlify hosting settings. Publish directory is the
repo root, no build command.
`BUILD_LOG.md` — build log: what was built, tech used, decisions,
and remaining steps.
Run Locally
Open `index.html` in a browser, or serve the folder:
```bash
python3 -m http.server 8000
```
Then open http://localhost:8000
Enquiry Form
The form is a Netlify Form named `varenix-enquiry`. It appears on the
Home page and on the Contact Us page, with the same form name and fields.
Submissions are stored in Netlify under Forms.
For email delivery, set in Netlify: Site settings → Forms → Form
notifications → Email notification → info@varenix.com, and confirm
the notification from that inbox.
If automatic submission fails, the site falls back to opening the
visitor's email app addressed to info@varenix.com, with the enquiry
pre-filled. Copy / download of the enquiry brief is also kept.
Deploy / Update on Netlify
Netlify deploys from this repo's `main` branch. To update the live
site, replace `index.html` (and `README.md` / `BUILD_LOG.md` when they
change) in the repo root and commit — Netlify redeploys automatically.
Build command: empty. Publish directory: `.`
Remaining Steps
Upload the current `index.html`, `README.md`, and `BUILD_LOG.md`
to the repo root and confirm the Netlify deploy succeeds.
Change the Netlify form email notification to info@varenix.com
and confirm it from that inbox.
Submit one test enquiry on the live site and confirm it arrives
at info@varenix.com.
Add the custom domain in Netlify (Domain management), update DNS
at the registrar, and confirm HTTPS is provisioned.
