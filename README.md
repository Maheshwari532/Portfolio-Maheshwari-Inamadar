# Maheshwari Inamadar - Portfolio

A modern, responsive personal portfolio built with plain HTML, CSS and JavaScript (no build step, no dependencies).

## Structure

```
portfolio/
├── index.html
├── style.css
├── script.js
├── images/
│   └── certificates/      <- put your certificate images here
└── README.md
```

## Run locally

Open `index.html` in any browser, or serve the folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000

## Sections

Home, About, Skills, Projects, Services, Achievements, Contact (plus dark/light theme toggle, scroll progress bar, typing effect and scroll-reveal animations).

## Adding your certificates

1. Scan or photograph each certificate and save it as a JPG or PNG.
2. Copy the files into `images/certificates/` using exactly these names:
   - `best-project-open-day-2026-27.jpg`
   - `invictus-2k25-python-quiz.jpg`
   - `invictus-2k24-logo-creation.jpg`
3. Refresh the page. The "View Certificate" buttons open them in a preview window.

Using a different name or a PNG/PDF? Change the `href` of that button in the Achievements section of `index.html`. PDFs open in a new tab; images open in the preview. Until a file is added, the button shows "This certificate will be uploaded soon."

To add another achievement, copy one `<article class="ach reveal">` block in `index.html`.

## Customise

- **Services**: edit the two `.service` cards in `index.html`.
- **Project descriptions**: edit the `.project` cards in `index.html`.
- **Photo**: replace the `.avatar` span with `<img src="images/me.jpg" alt="Maheshwari">` and add CSS `object-fit: cover; border-radius: 50%`.
- **Contact form**: opens a pre-filled Gmail compose tab. For direct delivery, create a free Formspree form and paste its URL into `FORM_ENDPOINT` in `script.js`.

## Deploy free

Push the folder to a GitHub repo and enable **Settings → Pages**, or drag the folder onto Netlify / Vercel.
