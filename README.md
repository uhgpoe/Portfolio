# Portfolio Website

A responsive, single-page portfolio built with plain HTML, CSS and JavaScript. No build step is needed.

## Run locally
Double-click `index.html`, or serve the folder:
```
npx serve .
```

## Replace your info later
| What | Where |
|------|-------|
| Name, title, tagline, bio, projects, experience, testimonials, contact details | `index.html` (search for `Your Name`, `you@example.com`, `City, Country`) |
| Typing roles in the hero | `ROLES` in `js/main.js` |
| Contact email for the form | `CONTACT_EMAIL` in `js/main.js` |
| Profile photo | Put it at `images/profile.jpg` and swap the `.avatar-placeholder` div for the `<img>` noted in the comment |
| Project images | Add `<img src="images/project1.jpg" alt="...">` inside each `.project-thumb` |
| CV | Put it at `cv.pdf` and set the "Download CV" link to `href="cv.pdf"` |
| Colors | `--accent` / `--accent-2` at the top of `css/style.css` |

## Contact form
- With no setup, **Send** opens the visitor's email app with the message filled in.
- To receive messages directly, create a free form at https://formspree.io and paste its endpoint into `FORM_ENDPOINT` in `js/main.js`.

## Deploy
- **Netlify:** drag and drop this folder at https://app.netlify.com/drop
- **Vercel:** `npx vercel`
- **GitHub Pages:** push to a repo, then go to Settings → Pages → Deploy from branch
