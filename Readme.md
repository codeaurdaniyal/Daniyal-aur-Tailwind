<div align="center">

<img src="assets/banner.svg" width="100%" alt="Tailwind CSS Practice"/>

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

[Quick start](#quick-start) · [Project structure](#project-structure) · [Learning notes](#learning-notes)

</div>

## Overview

A hands-on frontend learning project demonstrating Tailwind CSS 3.x through a responsive static website. It combines utility classes, custom breakpoints, CSS theme variables and vanilla JavaScript. The built example includes a hero section, content sections, a contact layout and a light/dark theme toggle on supported screen sizes.

## Website artwork

<img src="2_Build_With_Tailwind/dist/images/TailwindCSS-Ai-Generated-Image.png" alt="Tailwind-themed illustration included in the website assets" width="580"/>

*Existing AI-generated illustration from the project assets, not a browser screenshot.*

## Quick start

### View the existing build

Clone the repository and serve the committed static assets locally. Requires Python 3 for this optional local server; no Node build is needed to preview the existing CSS.

```bash
git clone https://github.com/codeaurdaniyal/Daniyal-aur-Tailwind.git
cd Daniyal-aur-Tailwind/2_Build_With_Tailwind/dist
python -m http.server 8000
```

Open [http://localhost:8000/website.html](http://localhost:8000/website.html). Stop the server with Ctrl+C. You can also open `dist/website.html` directly in a browser. Fonts and icons use external CDNs.

### Rebuild the Tailwind styles

Requires Node.js and npm. From the repository root:

```bash
cd 2_Build_With_Tailwind
npm ci
npx tailwindcss -i ./src/tailwind-setup.css -o ./dist/website.css --minify
```

For development, replace `--minify` with `--watch`. The repository currently has no npm start or build script; use the explicit Tailwind CLI command.

![Tailwind build workflow](assets/build-workflow.svg)

## Project structure

```text
Daniyal-aur-Tailwind/
├── 1_Tailwind_Docs/          # Learning notes
├── 2_Build_With_Tailwind/
│   ├── src/
│   │   └── tailwind-setup.css
│   ├── dist/
│   │   ├── website.html     # Static page markup
│   │   ├── website.css      # Compiled Tailwind CSS
│   │   ├── theme.config.css # Theme CSS variables
│   │   ├── website.js      # Theme toggle and localStorage
│   │   └── images/          # Existing visual assets
│   ├── tailwind.config.js   # Breakpoints and custom utilities
│   ├── package.json
│   └── package-lock.json
├── assets/                   # Documentation graphics
└── Readme.md
```

## Code walkthrough

| File | Responsibility |
| --- | --- |
| [website.html](2_Build_With_Tailwind/dist/website.html) | Page sections, utility classes and responsive layout |
| [theme.config.css](2_Build_With_Tailwind/dist/theme.config.css) | Theme-related CSS custom properties |
| [website.js](2_Build_With_Tailwind/dist/website.js) | Theme toggle, icon changes and persistent theme preference |
| [tailwind.config.js](2_Build_With_Tailwind/tailwind.config.js) | Content scanning, extended colors and breakpoints |
| [tailwind-setup.css](2_Build_With_Tailwind/src/tailwind-setup.css) | Tailwind base, components and utilities directives |

## Learning notes

- [What is Tailwind?](1_Tailwind_Docs/1_What_Is_Tailwind.md)
- [Tailwind CLI setup](1_Tailwind_Docs/2_Setup_Tailwind_With_CLI.md)
- [Utility classes](1_Tailwind_Docs/3_Tailwind_Classes.md)
- [Minifying CSS](1_Tailwind_Docs/5_Minify_Tailwind_CSS.md)

This is a learning repository, not a production framework. Further work includes checking responsive behavior, improving accessibility, reviewing mobile navigation and expanding the notes. The project uses Tailwind 3.x; setup commands are specific to that version.

## Contributing

Suggestions and focused improvements are welcome. Check the existing code before proposing changes. The repository does not currently declare an open-source license; review asset and source permissions before redistribution.

Maintained by [Daniyal Saleem](https://github.com/codeaurdaniyal).
