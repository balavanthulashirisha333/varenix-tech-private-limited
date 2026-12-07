# Varenix Tech Private Limited

Corporate website for Varenix Tech Private Limited — staffing and recruitment.

Tagline: Connecting Talent. Powering Technology.

## Services

- Permanent Recruitment
- Contract Staffing
- MSP (Managed Service Provider)
- RPO (Recruitment Process Outsourcing)

## Contacts (temporary — update before launch)

- Anil Kumar — anilwords@gmail.com — +91 77022 33112
- Anand — anilwords@gmail.com — +91 77022 33112

Both contacts currently share the same email and phone. Replace with final
details when they are confirmed.

## Brand

- Navy Blue — Trust | Stability | Expertise
- Teal — Growth | Innovation | Progress
- The "A" in Varenix stands for the founders, Anand & Anil.

## Files

- `index.html` — the whole website in one self-contained file. No build step.
  No third-party scripts, fonts, or trackers. All images are embedded.
- `netlify.toml` — Netlify hosting settings. Publish directory is the repo root.
- `BUILD_LOG.md` — full build log: what was built, tech used, decisions,
  and the remaining steps to go live.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Enquiry form

The form is a Netlify Form named `varenix-enquiry`.

- It works only after the site is deployed on Netlify.
- On Netlify, submissions are stored under Forms.
- To also receive them by email, turn on in Netlify:
  Site settings → Forms → Form notifications → Email notification
  → anilwords@gmail.com
- Until the site is on Netlify, a failed submission falls back to opening
  the visitor's email app, addressed to anilwords@gmail.com, with the
  enquiry pre-filled. Copy / download of the enquiry brief is also kept
  as a fallback.

## Deploy on Netlify

1. Push this repo to GitHub.
2. In Netlify: Add new site → Import an existing project → GitHub →
   select this repo.
3. Build command: leave empty. Publish directory: `.`
4. Deploy.
5. In Netlify, enable the email notification for the form (see above).
6. Submit one test enquiry and confirm it arrives.
7. Add the custom domain in Netlify: Site settings → Domain management →
   Add a domain, then update DNS at the domain registrar (see BUILD_LOG.md).

## Next steps to go live

See `BUILD_LOG.md` — "Next steps to go live" — for the full checklist.
