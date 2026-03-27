# Frontend Developer Intro Page

A minimal portfolio-style single-page site built for showcasing frontend skills, with responsive design using Tailwind CSS and custom typography.

## 📦 Project Structure

- `index.html` - main page with hero section and button.
- `images/` - assets folder for background and other visuals.
- `README.md` - documentation file.

## ✨ Features

- Hero banner
- Responsive typography and spacing via Tailwind CSS
- Google Fonts integration (`Poppins`)
- Background image support (configurable in CSS)
- Accessible structure (semantic HTML)

## 🚀 Getting Started

1. Clone repository:

```bash
git clone <your-repo-url>
cd intro-page
```

2. Open the page in your browser:

```bash
xdg-open index.html
# or double-click index.html in your file manager
```

3. Add or update background image:

- Place image in `images/background.jpg`
- Or edit `index.html` and change `background-image` URL under `<style>`:

```css
body {
  background-image: url('images/background.jpg');
}
```

## 🛠️ Customization

- Tailwind classes inside `index.html` can be customized freely.
- Update headings, text, button actions, and section styling.
- Add new sections below the hero `<section>` as needed.

## 📁 Optional Enhancements

- Add a navigation bar
- Add a project cards section and contact form
- Bring in Tailwind components (cards, modal, more buttons)
- Add JavaScript for animation, smooth scroll, and interactive toggles

## ✅ Live Preview

- Use Live Server extension in VS Code:
  - Quick preview: right-click `index.html` → "Open with Live Server"

## 🧩 Troubleshooting

- If background doesn't appear, check path and case sensitivity; use absolute URL for remote images.
- If fonts don’t load, confirm network access to Google Fonts URL.

## 📜 License

This project is provided as-is under the MIT License. Feel free to modify and use for personal portfolio or learning.
