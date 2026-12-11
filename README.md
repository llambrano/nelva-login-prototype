# Nelva app login — redesign prototype

Clickable prototype of the redesigned sign-in for the Nelva patient app. Open `index.html` in a browser (or GitHub Pages).

## Screens
- **Sign in** — email + password, Face ID button, Continue with Apple / Google, Forgot password, Create an account.
- **Wrong password** — inline error under the password field.
- **Returning user · Face ID** — shown after a first sign-in once Face ID is turned on; "Use password instead" and "Switch account".
- **Current (v1.1.5)** — today's screen, for comparison.

## Notes for the build
- Logo: `assets/nelva-logo-for-dark-backgrounds.png` from the Nelva brand kit. Background #123F43, teal #2AB7B3, coral #F47C6B. UI font: Figtree.
- Tagline: "Your care, from first visit to full recovery."
- On iOS, an app that offers Google sign-in generally must also offer Sign in with Apple — ship both together.
- Face ID (or Android face/fingerprint unlock) is offered after the first sign-in ("Turn on Face ID?"); it is not a first-time sign-in method.
- Labels sit above the fields; text and buttons meet WCAG AA contrast; tap targets are at least 44 px.

Design canvas: https://claude.ai/artifact/PvMk5G1dwNfvyhpXamxULa
