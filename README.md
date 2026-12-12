# Rehoboth / TGS church website — implementation handoff

This is a responsive static multi-page website built from the supplied `TGS - Home.html` export and its companion assets ZIP.

## Included
- Home, About, Ministries, Sermons & Media, Events, Give, Contact & Visit pages
- Responsive mobile navigation and light/dark theme toggle
- Existing church name/identity, mission wording, Sunday service schedule, Love/Peace/Justice values and map link retained from the supplied page
- Contact form that prepares an email draft (not a server-side submission system)
- Basic page titles, descriptions and social metadata

## Theme recovered from supplied `variables.css`
- Light background: #fcf7fa; dark background: #0A0A0F
- Light surface: #F7F8F9; dark surface: #14141F
- Light border: #D4D5D6; dark border: #26263A
- Accent: #ff9800 (light) / #E2A921 (dark)
- Text: #212121 (light) / #F6EFDD (dark)
This preserves the palette found in the attached website export, rather than substituting a different theme.

## Before publishing
1. Verify the displayed email `info@offensivecreative.org` and phone `+254 110 000 000`; they may be builder/demo placeholders.
2. Confirm exact church name styling (REHOBOTH / The Gospel Station), address and service schedule.
3. Add official church history, leadership profiles, doctrinal statement and ministry leaders.
4. Add the official livestream/YouTube URL and sermon media.
5. Add verified M-Pesa/bank giving details. No payment details have been invented.
6. Connect the contact form to a backend or form service if you need submissions stored centrally; current version opens the visitor's email app.
7. Add real upcoming events and event registration links.
8. Confirm legal/privacy wording and cookie requirements applicable to the site's hosting and integrations.

## Deployment
Upload the contents of this folder to the website's document root (or map the files into the relevant Frappe Website routes). This is a standalone static implementation; it does not automatically publish to the live domain or modify the existing Frappe Builder site.
