# Simple Bootstrap 5 Blog

A responsive blog layout built with Bootstrap 5 CDN. Includes a navbar, responsive card grid for posts, and a footer with social icons.

## Features
- Navbar with brand and links (`Home`, `About`, `Contact`)
- Responsive blog cards (image, title, description, read more button)
- Bootstrap grid for layout (`row-cols-1 row-cols-sm-2 row-cols-lg-3`)
- Footer with Bootstrap Icons (Twitter/X, GitHub, LinkedIn, Instagram)
- Uses Bootstrap 5 and Bootstrap Icons via CDN

## Tech/Tools
- Bootstrap 5 (CDN)
- Bootstrap Icons (CDN)
- Works in any modern browser

## Getting Started
1. Open `index.html` directly in your browser, or run a local server to test routing and assets.
2. To serve locally with Python:

   ```bash
   # From the project root
   python3 -m http.server 8000
   # Then open http://localhost:8000 in your browser
   ```

## Customize
- Edit text, badges, and colors in `index.html`.
- Replace placeholder images by updating the `src` URLs in the card images.
- Use Bootstrap utility classes for spacing and colors (e.g., `py-5`, `text-secondary`, `bg-light`).

## Structure
```
Task 8/
├─ index.html   # Main page with Bootstrap components
└─ README.md    # This file
```

## CDN References
- Bootstrap CSS/JS: https://getbootstrap.com/
- Bootstrap Icons: https://icons.getbootstrap.com/

## License
This project is provided for educational/demo purposes. Replace or extend as needed.
