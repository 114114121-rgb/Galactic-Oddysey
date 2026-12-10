Project Summary: Interactive 360° Starry Night Web Simulation

In this project, I combined five core web vector, canvas, and CSS layout techniques into a single standalone HTML file (360° Nocturne Sky):

Inline SVG Minimal Line Icons (<svg> + CSS Transitions):

Built three control dock icons (Constellations, Meteor Shower, Cabin & Wish) using a uniform viewBox="0 0 24 24", stroke-width="1.75", stroke-linecap="round", stroke="currentColor", fill="none", and aria-hidden="true".

Controlled dimensions externally via CSS (48px × 48px) and applied smooth :hover transitions shifting the color from deep navy (#0f233a) to warm gold (#c29b38) with a subtle scale(1.12) lift.

Also created a multi-layered vector Moon using SVG <radialGradient> and a dynamic <mask> ellipse to cycle through lunar phases on click.

HTML5 <canvas> 360° Moving Particle & Constellation Engine:

Rendered a full-viewport deep-blue (#0f233a) night sky driven by requestAnimationFrame with devicePixelRatio scaling and responsive window.resize handling so stars remain sharp on high-DPI displays.

Implemented a seamless 360° horizontal azimuth projection (0°–360°) with drag-to-pan inertia and keyboard/compass navigation across seven constellations (Orion, Sagittarius, Aquarius, Leo, Cygnus, Ursa Major, Cassiopeia), the Milky Way dust band, and the Andromeda Galaxy (M31), alongside 55 drifting white and warm-gold particles and interactive shooting stars.

Kept the page title and subtitle as selectable HTML elements (user-select: text) layered above the canvas (z-index: 3).

CSS Geometric Image Cropping (border-radius & clip-path):

Inside the Cabin modal's Astrophotography tab, framed the left portrait card as a 180px circle using border-radius: 50% and a 4px #c29b38 border, and styled the right poster card with a 20% bottom-right diagonal cut using clip-path: polygon(0% 0%, 100% 0%, 100% 80%, 80% 100%, 0% 100%).

Applied object-fit: cover to prevent aspect-ratio distortion, added onerror fallback handlers displaying #0f233a navy placeholders, and implemented smooth transform: scale(1.05) hover magnification without !important.

Google Material Symbols Outlined Icon Font (CDN + Flexbox RWD):

Loaded location_on, call, and mail icons from the Google Fonts Material Symbols Outlined CDN, styled at font-size: 24px in #c29b38, and vertically aligned them with contact text using Flexbox (align-items: center).

Added a @media (max-width: 599px) breakpoint so the horizontal contact strip stacks vertically on narrow mobile screens.

SVG Line-Drawing Animation (stroke-dasharray, stroke-dashoffset, @keyframes):

Created a viewBox="0 0 100 100" confirmation icon (#1b4d3e deep green, 6px stroke, round caps) inside the Make a Star Wish form.

Sequenced the outer circle (0.8s) followed by the checkmark (0.5s delay 0.8s) using forwards fill mode, included @media (prefers-reduced-motion: reduce) for accessibility, and wired a Replay Checkmark button that clones and replaces the SVG node to re-trigger the animation.
