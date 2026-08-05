# Chaipo Adda Website

A simple static website for "Chaipo Adda" — a small cafe/food site built with plain HTML, CSS, and JavaScript. This repository contains the site sources and assets used for a lightweight, responsive landing page.

## Features

- Single-page static site using semantic HTML
- Responsive layout with CSS
- Small client-side JavaScript for interactivity
- Images and other assets organized under an assets/images directory

## File structure

```
chaipo-adda-website/

├── index.html        # Main HTML file
├── style.css         # Styles for the site
├── script.js         # Client-side JavaScript
├── images/           # Images used by the site (logo, photos)
│   ├── logo.png
│   ├── burger.jpg
│   ├── vada-pav.jpg
│   └── cafe.jpg
└── assets/           # Additional assets (fonts, icons, etc.)
```

## How to use

1. Clone the repository:

```bash
git clone https://github.com/chaipoadda-star/supreme-octo-spoon.git
cd supreme-octo-spoon/chaipo-adda-website
```

2. Open `index.html` in a browser or serve the folder with a static server:

```bash
# using Python 3
python -m http.server 8000
# then visit http://localhost:8000
```

## Recommended improvements

- Add a proper favicon and improved SEO meta tags
- Improve accessibility (ARIA roles, better contrast, keyboard navigation)
- Add a contact form or link for online orders
- Optimize images and add srcset for responsive images

## Deployment

This site can be deployed easily to GitHub Pages. Place the site contents in the repository root or the `docs/` folder and enable Pages in repository settings.

## License

This project currently has no license file. If you want to make it open-source, consider adding an MIT or Apache 2.0 license.

## Contributing

Contributions are welcome. Please open issues or submit pull requests with improvements.
