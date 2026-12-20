# VisaFlow (archival copy)

Static archival copy of the VisaFlow visa consultancy website template, extracted from the Framer-published reference site for preservation and review.

- Source URL: https://visaflow.framer.website/
- Live copy: https://abizglobalservices.github.io/visaflow/?v=3
- Pages: 18 (Home, About, Blog, Contact, Privacy, Terms of Service, 6 visa service pages, 6 blog articles) plus a 404 page

## Legal note

This is an archival copy of a Framer-published template site. All branding, text, images and other content belong to their respective owners (the original template creators). This copy is kept for archival and review purposes; do not present the content as your own. See LICENSES.md for third-party components.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/ . To simulate the GitHub Pages sub-path, serve the parent folder and open http://localhost:8000/visaflow/ .

## Notes

- Analytics/trackers from the reference (Framer events) and Framer editor chrome were removed.
- Forms are visually preserved but real submission is disabled; connect them to a form backend before real use.
- Backend features (form processing, search indexing, accounts, payments) do not run on static hosting.
