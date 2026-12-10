# KEYNOVA — Password Studio

A premium, responsive password generator built with HTML, CSS and vanilla JavaScript.

## Features
- Cryptographically secure randomness via the browser Web Crypto API
- Password length from 8 to 64 characters
- Uppercase, lowercase, numbers and symbols
- Exclude visually similar characters
- Strength indicator and one-click clipboard copy
- Responsive interface and custom SVG logo
- No backend, account, tracking or password storage

## Run locally
Open `index.html` in a modern browser. No build tools or dependencies are required.

## GitHub Pages
In repository **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/(root)**, then save.

## Security
Passwords are generated in-browser using `crypto.getRandomValues()` and rejection sampling. They are not transmitted or saved by this app. The strength label is a lightweight estimate, not a formal password audit.
