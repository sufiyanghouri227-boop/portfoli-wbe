# Alex Mercer — Portfolio

A 10-page, fully responsive portfolio website built with vanilla HTML5, CSS3 and JavaScript. No frameworks, no build step.

## Pages
1. `index.html` — Home / landing
2. `about.html` — About
3. `services.html` — Services & skills
4. `portfolio.html` — Project gallery (with filter)
5. `blog.html` — Insights / writing
6. `testimonials.html` — Testimonials & case studies
7. `contact.html` — Contact form (with client-side validation)
8. `resume.html` — Resume / CV
9. `faq.html` — Frequently asked questions
10. `legal.html` — Privacy, terms & impressum (footer page)

Plus a custom `404.html`.

## Run locally
Just open `index.html` in a browser, or serve the folder:

```bash
npx serve .
# or
python3 -m http.server
```

## File structure
```
/
├── index.html ... legal.html, 404.html
├── css/style.css   — design system + all components
├── js/main.js      — nav, scroll reveal, validation, filters, counters
└── images/         — hero, avatar, projects, blog
```
