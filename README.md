# AveFold – Personal Developer Profile

A responsive personal developer profile webpage created as part of the **AveFold Software Engineer Practical Assignment**.

The project presents professional information, technical skills, and interactive features through a clean, modern interface designed for desktop and mobile devices.

## Overview

The webpage showcases a personal developer profile with a responsive profile card, interactive light/dark mode switching, and clipboard functionality.

It is implemented using vanilla HTML, CSS, and JavaScript in a single HTML file without requiring any frontend frameworks or backend services.

## Features

- **Personal Profile:** Displays name, professional role, and a short introduction.
- **Technical Skills:** Showcases three technical skills: React.js, Node.js, and TypeScript.
- **Light/Dark Mode:** Interactive theme toggle with smooth transitions.
- **Theme Persistence:** Remembers the selected theme using localStorage.
- **System Theme Detection:** Respects the operating system's preferred color scheme on the first visit.
- **Copy Email:** Copies the displayed email address to the clipboard with visual confirmation.
- **Responsive Design:** Supports desktop, tablet, and mobile screen sizes.
- **Accessibility:** Includes semantic HTML, keyboard-friendly controls, and visible focus states.
- **Error Handling:** Provides feedback when clipboard operations fail.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and semantic markup |
| CSS3 | Styling, responsive layouts, and animations |
| JavaScript | Interactive functionality and theme management |
| localStorage | Theme preference persistence |
| Clipboard API | Email copying functionality |

## Project Structure

```text
avefold-profile-card/
│
└── index.html
```

All HTML, CSS, and JavaScript are contained within `index.html`.

## Getting Started

### Prerequisites

- A modern web browser such as Google Chrome, Microsoft Edge, or Firefox.
- No package installation or build tools are required.

### Run Locally

1. Clone or download the project.
2. Navigate to the project directory.
3. Open `index.html` in your web browser.

Alternatively, start a local development server:

```bash
python -m http.server 8000
```

Open the following URL:

```text
http://localhost:8000
```

A local server is recommended for testing browser clipboard functionality.

## Testing

The following functionality was checked during development:

- Light and dark theme switching.
- Theme preference persistence after refreshing.
- Operating system color scheme detection.
- Email copying and success feedback.
- Clipboard failure feedback.
- Responsive layouts from 320px mobile width to desktop.
- Keyboard navigation and visible focus states.
- JavaScript syntax and browser console errors.
- Horizontal overflow on smaller screens.

## Assignment Information

**Organization:** AveFold

**Position:** Software Engineer

**Assignment:** Practical Assignment – Personal Profile Card Webpage

**Candidate:** Shashank Shekhar

## Running the Project

No backend, database, or external frontend framework is required.

Simply open `index.html` in a supported browser to use the application.

---

Developed as part of the AveFold Software Engineer recruitment assessment.
