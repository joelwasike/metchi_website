# Metchi website

Static landing and legal pages for the Metchi app. Same theme as the app (dark + red, Poppins).

## Contents

- **index.html** – Landing page (hero, features, CTA)
- **about.html** – About Metchi, mission, for clients & companions
- **privacy.html** – Privacy policy
- **terms.html** – Terms and conditions
- **contact.html** – Contact form (front-end only; wire to your backend or email service to receive messages)
- **child-safety.html** – Child Safety Policy (standards against child sexual abuse and exploitation / CSAE); use this URL for Play Store’s “externally published standards against CSAE” link

## Structure

```
website/
├── css/
│   └── style.css    # Shared styles (theme, layout, components)
├── js/
│   └── main.js     # Nav toggle and shared behavior
├── index.html
├── about.html
├── privacy.html
├── terms.html
├── contact.html
└── README.md
```

## Running locally

Open `index.html` in a browser, or serve the folder with any static server, e.g.:

```bash
cd website
python3 -m http.server 8000
# or: npx serve .
```

Then visit `http://localhost:8000`.

## Theme

Colors match the app: background `#0D0D0F`, surface `#1A1A1E`, primary `#E53935`, accent orange `#FF6B35`, text white/secondary/muted. Font: Poppins (Google Fonts).
# metchi_website
