# AveFold Profile Card

Built a responsive, single-page professional profile for Mohammad Yasin with a generated portrait, technical skills, professional details, and light/dark themes. Static checks verified the inline JavaScript syntax, document structure, required content, local image reference, and selected color-contrast ratios; interactive browser behavior and viewport overflow were not runtime-tested.

## What’s included

- `index.html` contains the semantic HTML, CSS, and vanilla JavaScript.
- `assets/mohammad-yasin-profile.png` is the generated portrait used in the profile identity section.
- The profile card includes the supplied introduction, React.js, Node.js & Express.js, MongoDB, Bangladesh, role, focus, availability status, and copyright footer.

## How it works

### Theme control

The theme is initialized before the page styles are applied to reduce a flash of the wrong theme. A saved choice in `localStorage` takes precedence; if there is no saved choice, the page uses the operating system’s light or dark preference and follows later system changes. The toggle updates its visible label, accessible name, pressed state, and browser theme-color metadata.

### Copy Profile

The button creates a short summary of Mohammad Yasin’s role and skills, then tries the Clipboard API. If that API is unavailable or rejects the write, it attempts a temporary textarea fallback. A live notification reports success or failure, and repeated clicks are guarded while a copy is in progress.

### Layout and accessibility

CSS Grid and Flexbox arrange the card, skills, and professional details. Media queries adapt the layout down to 320px. The page includes a skip link, semantic skills and description lists, descriptive portrait text, visible keyboard focus, live status feedback, and reduced-motion handling. Colors and spacing are managed with CSS custom properties; no third-party libraries or remote assets are required.

## Verification

Checks actually run:

- Both inline JavaScript blocks parsed successfully with Node.js.
- Static checks passed for balanced markup, unique IDs, ARIA and fragment references, required profile content, the local portrait asset, and the absence of external web dependencies.
- Selected light and dark text/surface contrast ratios were calculated and passed 4.5:1: light 4.79:1 and 4.67:1; dark 7.63:1 and 5.24:1.

The local browser tool rejected the page’s `file://` URL. As a result, the theme toggle, saved preference after refresh, Clipboard API, browser console, actual screen-reader output, and responsive overflow were not runtime-tested.

## Run and manually test

1. Open `index.html` directly in Chrome or Edge.
2. Click the theme button, refresh, and confirm the selected theme remains. To check the system preference, remove `avefold-profile-theme` from local storage, emulate `prefers-color-scheme` in DevTools, and reload.
3. Click **Copy profile** and check the clipboard and success notification. If both clipboard methods fail, confirm the error notification appears.
4. Use DevTools’ device toolbar at 320px, 375px, tablet, and desktop widths. Check for horizontal scrolling; in the console, compare `document.documentElement.scrollWidth` with `window.innerWidth`.
5. Tab through the controls to check focus visibility and keyboard operation. Emulate `prefers-reduced-motion: reduce` in DevTools to inspect the reduced-motion behavior.

## Evaluation criteria

| Criterion | Evidence in this project |
|---|---|
| Understanding and implementation | The requested profile content, skills, details, themes, copy action, and responsive rules are included. |
| Functionality and quality | The page uses one HTML entry point, CSS custom properties, clear sections, local assets, and vanilla JavaScript. Runtime behavior still needs browser verification. |
| Problem-solving and technical approach | The theme follows saved and system preferences; clipboard failures have a fallback and visible feedback; the layout adapts with CSS breakpoints. |
| Creativity and improvements | The profile uses the supplied generated portrait, a restrained developer-themed visual, skill badges, availability status, and subtle motion. |
| Testing and troubleshooting | Static checks and selected contrast calculations passed. Browser interaction and viewport tests are documented above but were not performed here. |
| Ability to explain the implementation | This README describes the structure, key behavior, verification status, and local test steps. |
