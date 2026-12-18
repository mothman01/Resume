# Michael Cogan: resume and portfolio site

Live at **[resume.heigen.io](https://resume.heigen.io)**: my resume, selected projects, and an
interactive oscillator demo. It's a hand-written static site (HTML, CSS, and a little JavaScript,
no framework), hosted on GitHub Pages behind Cloudflare.

My web design business, Lamp and Grid, has its own site at
[lampandgrid.com](https://lampandgrid.com) ([repo](https://github.com/mothman01/lampandgrid)).

## Resume PDFs

| PDF | For | Source |
|---|---|---|
| [Embedded & systems software](Michael_Cogan_Embedded_Software_Engineer.pdf) | Aerospace and defense internships and co-ops | `resume_ats.html` |
| [Software engineering](Michael_Cogan_Resume_General.pdf) | Full-stack, tools, and general software internships | `resume_general.html` |
| [Web developer](Michael_Cogan_Web_Developer.pdf) | Part-time web development roles and freelance clients | `resume_web.html` |

Each PDF is printed from its HTML source with headless Firefox, so the HTML is the file to edit.
All three must stay one page.

## Files

- `index.html`, `style.css`, `main.js`: the resume site
- `oscillator-demo.html`, `demo.js`, `engine.js`: the oscillator simulator demo
- `icons.svg`: icon sprite (Font Awesome Free paths)
- `404.html`, `robots.txt`, `sitemap.xml`, `CNAME`: hosting files
- `services.html`: forwards to lampandgrid.com, where the web services page moved

## Run it locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

then visit http://localhost:8000.
