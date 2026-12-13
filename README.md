# Sheela Koppikar Vidya Mandir (SKVM)

The official website for **Sheela Koppikar Vidya Mandir, Dharwad** — a school
established in 1986, built around the idea of *building leaders with heart & soul*.

This is a fast, dependency-free static website: plain HTML, CSS and JavaScript.
There is no build step and no framework to install.

## Pages

| Page | File |
| --- | --- |
| Home | `index.html` |
| About | `about.html` |
| Academics | `academics.html` |
| Admissions | `admissions.html` |
| Admission Process | `admission-process.html` |
| Events | `events.html` |
| Life at SKVM | `life-at-skvm.html` |
| Monthly Competitions | `monthly-competitions.html` |
| School Assembly | `school-assembly.html` |
| Sports | `sports.html` |
| Classroom Activities | `classroom-activities.html` |
| Mental Math | `mental-math.html` |
| Spell Bee | `spell-bee.html` |
| Sambhramada Shanivaar | `sambhramada-shanivaar.html` |
| Science Exhibition | `science-exhibition.html` |
| Contact | `contact.html` |

## Project structure

```
.
├── index.html                 # 16 static pages
├── *.html
├── css/
│   └── styles.css             # All site styles
├── js/
│   └── main.js                # Mobile nav, scroll reveal, small interactions
└── assets/
    └── images/                # Photos used across the site
        └── gallery/           # Event and activity gallery images
```

## Run locally

No installation required. Either:

1. Open `index.html` directly in a browser, **or**
2. Serve the folder locally (recommended):

   ```bash
   python -m http.server 8000
   ```

   Then visit <http://localhost:8000>.

## Deployment

GitHub Pages is deployed through the workflow in `.github/workflows/pages.yml`.

1. In **Settings → Secrets and variables → Actions → Variables**, create a repository variable named `GTM_CONTAINER_ID` and set it to the GTM container ID (for example, `GTM-ABC1234`). Leave the variable unset or empty to keep GTM disabled.
2. In **Settings → Pages**, change **Build and deployment → Source** to **GitHub Actions**.
3. Merge changes to `main` to trigger deployment, or run the **Deploy to GitHub Pages** workflow manually.

The workflow builds a deployment copy of the static site and injects the validated variable into the GTM bootstrap in `js/main.js`. The repository source remains blank and does not contain the live container ID. The GTM ID is public configuration, so use a repository Variable rather than a Secret.

## Editing

- **Content:** edit the relevant `.html` file directly.
- **Styling:** all styles live in `css/styles.css`.
- **Behaviour:** navigation and scroll effects live in `js/main.js`.
- **Images:** add or replace files in `assets/images/` and update the `src`
  attributes that reference them.

## License

All content and photographs belong to Sheela Koppikar Vidya Mandir.

## Analytics setup (Google Tag Manager and GA4)

The shared site script in `js/main.js` contains the optional GTM bootstrap and pushes school enquiry events to `window.dataLayer`. The GTM container ID is intentionally left blank in source; no container ID or GA4 Measurement ID is committed.

To enable tracking, set the repository Actions Variable `GTM_CONTAINER_ID` (format: `GTM-XXXXXXXX`). The Pages workflow injects it into the deployment artifact; it is not committed to the source. In GTM, configure a Google tag using the GA4 Measurement ID and an **All Pages** trigger, then publish the container.

Custom data-layer events: `admission_page_view`, `admission_process_view`, `contact_page_view`, `phone_click`, `email_click`, `directions_click`, `admission_enquiry_click`, and `admission_cta_click`. Create matching GA4 Event tags in GTM using Custom Event triggers, then verify with Tag Assistant before publishing.
