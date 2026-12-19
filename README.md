# Wahj website (wahj.link)

The public landing page for **Wahj / وهج**, an iOS habit app. This repository is the website only. The app and its code live in a separate repository and are not touched here.

## Hosting
- Static site served by **GitHub Pages** from the `main` branch. Pushing to `main` publishes it.
- The custom domain `wahj.link` is set by the `CNAME` file.

## Pages
| File | What it is |
| --- | --- |
| `index.html` | Landing page, Arabic first with an English switch (`?lang=en`): hero with app recording, four feature cards, how it works, story, FAQ, launch sign-up and contact, footer |
| `contact.html` | Contact Us page (name, email, message) |
| `privacy.html` | Privacy policy, Arabic and English |
| `404.html`, `invite.js` | Not-found page and invite-link handling |
| `assets/` | Hero recordings and poster images, Arabic and English |

Everything for a page (styles, scripts, text in both languages) is in that page's single HTML file. English text lives in the `EN` object in `index.html`.

## Feature cards
The four cards show their subject at rest and open on hover, focus or tap (on phones, the card in view):
- **Routine** and **Friends** are drawn natively in HTML and SVG. The habit name, friend name and numbers are demo values, not real app data.
- **Stars from the sky** is an animated SVG constellation with a rotating orbit.
- **Missed a day?** is Nujaima with a rotating orbit.
- All motion stops when the visitor has Reduce Motion turned on.

## Forms
- **Launch list:** posts to a MailerLite embedded form (double opt-in, Google reCAPTCHA, loaded only when someone starts typing). The IDs in the page are public form identifiers, not secrets.
- **Contact:** posts to Web3Forms with a public access key. Web3Forms currently blocks the `.link` domain ending, so this form cannot send until they allow `wahj.link` or the service is replaced.

## Preview locally
Open `index.html` in a browser, or run `python3 -m http.server` in this folder. The sign-up's reCAPTCHA may not load from `localhost`.
