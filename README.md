# PDFHug: PDF Tools Hub (Frontend)

A responsive, single-page frontend for a collection of PDF tools, built with HTML, Tailwind CSS and vanilla JavaScript.

> **Note:** This is a **UI prototype**. File selection and the processing animation work, but no PDF is actually read, changed or downloaded yet. The success message is simulated.

## Features

- Responsive grid layout for mobile, tablet and desktop
- 30 tool cards in six categories
- Popup window for each tool with PDF file selection
- Simulated processing state and success notification
- Dark mode, saved in the browser with `localStorage`
- Smooth scrolling and a typewriter heading animation

## Tools Shown in the Interface

| Category | Tools |
|---|---|
| Edit PDF | Edit, Rotate, Crop, Add Watermark, Add Page Numbers, Redact, Compare |
| Organize PDF | Merge, Split, Remove Pages, Extract Pages, Organize, Scan to PDF |
| Convert to PDF | JPG, Word, Excel, PowerPoint, HTML |
| Convert from PDF | JPG, Word, Excel, PowerPoint, PDF/A |
| Optimize PDF | Compress, Optimize, Repair, OCR |
| Secure PDF | Protect, Unlock, Sign |

## Built With

- HTML5
- [Tailwind CSS](https://tailwindcss.com/) (CDN) with custom CSS
- Vanilla JavaScript
- [Remix Icon](https://remixicon.com/)
- Google Fonts (Inter and Pacifico)

## Getting Started

No installation or build step is needed. An internet connection is required for the styles, icons and fonts.

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   ```
2. Open the project folder.
3. Open `index.html` in your browser.

## Project Structure

```
├── index.html    # Markup, styles and scripts
└── README.md
```

## Roadmap

- [ ] Add real PDF processing (for example, with [pdf-lib](https://pdf-lib.js.org/))
- [ ] Allow multiple files for Merge PDF and other file types for conversion tools
- [ ] Make the mobile menu button work
- [ ] Create the linked pages (Blog, About, Contact, Privacy and others)

## Author

**Mouzam**
