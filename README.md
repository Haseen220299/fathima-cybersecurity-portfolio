# Fathima Fajeela Haseen — Cybersecurity Portfolio

A lightweight, responsive personal portfolio built with semantic HTML, CSS and vanilla JavaScript. The content is based on the supplied resume and avoids adding unsupported work history, certifications, projects or technical claims.

## Project structure

```text
fathima-cybersecurity-portfolio/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── assets/
│   └── images/
└── README.md
```

## Run locally

1. Extract the project folder.
2. Open `index.html` in a modern browser.

For a local development server, open a terminal in this folder and run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Updating your content

Open `index.html` in a text editor. Comments identify the main editable areas.

### Update About

Find the `<!-- ABOUT ME -->` section and edit the paragraphs to reflect your current interests and experience. Keep statements tied to work you can substantiate.

### Add a cybersecurity project

Find `<!-- PROJECTS -->`. Duplicate an `<article class="project-card">` block and update:
- Project title and security domain
- Objective and scenario
- Environment and tools
- What you personally implemented and tested
- Security concepts demonstrated
- Results and lessons learned
- Links to approved public evidence

Use `<details>` and `<summary>` for expandable project details. Label home labs and educational exercises clearly. Do not publish client data, internal logs, screenshots or procedures without permission.

### Update skills

Find `<!-- SKILLS -->`. Add or remove tags inside the relevant `.skill-tags` container. List only tools and concepts you have actually used or studied, and be clear about the level of experience where necessary.

### Add certifications

Find `<!-- EDUCATION -->` and the `Certifications` column. Add only credentials you have earned. If a certification is in progress, label it clearly as “In progress” rather than completed. Add credential links only if they are public and valid.

### Replace or add images

The `assets/images/` folder is available for your approved profile photo, project diagrams or other portfolio images. If you add an image, use descriptive alt text, compress it for the web, and avoid screenshots containing sensitive information. The current design does not require images.

### Update social links and contact details

Find `<!-- CONTACT DETAILS / SOCIAL LINKS -->` near the bottom of `index.html`. Replace:
- `[EMAIL]`
- `[LINKEDIN_URL]`
- `[GITHUB_URL]`

with public contact details you explicitly approve. The email link currently uses a placeholder and must be updated before publishing. Do not add a private phone number unless you explicitly want it public.

Also update the Open Graph and page metadata in the `<head>` if your headline or profile changes.

## Publishing later

This is a static site and can be hosted using GitHub Pages:
1. Create a GitHub repository for the portfolio.
2. Upload the contents of this folder to the repository.
3. In repository **Settings → Pages**, select the deployment source/branch as appropriate.
4. Wait for GitHub Pages to publish the site, then check the public URL on desktop and mobile.
5. Replace placeholder contact and social links before sharing the URL.

Other static hosts can also serve these files. No database, backend, API key or build step is required.

## Privacy and accuracy checklist

Before publishing:
- Replace contact placeholders only with details approved for public display.
- Confirm the public LinkedIn and GitHub URLs.
- Confirm that employer and project descriptions are permitted for public use.
- Do not publish client names, client screenshots, logs, IP addresses, indicators, internal procedures or confidential reports.
- Add screenshots, repository links and project outcomes only when they are genuine and approved.
- Confirm employment dates and any experience-duration claim before adding a total-years statement.
- Verify all certification names and add credential links if available.

## Accessibility and security notes

- Uses semantic page sections, a skip link, keyboard-visible focus states and responsive navigation.
- Includes reduced-motion support.
- No trackers, cookies, analytics, external scripts, forms or backend services.
- External links that open in a new tab use `rel="noopener noreferrer"`.
