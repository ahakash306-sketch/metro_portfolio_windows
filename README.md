# Akash — portfolio

A dependency-free static portfolio. All runtime assets are local; no installation or build step is required.

## Preview

From this folder, run `python3 -m http.server 4173`, then open `http://localhost:4173`.
Use a web server rather than opening the HTML file directly so the security policy and media work consistently.

## Publish with GitHub Pages

Upload the contents of this folder to your repository root. Configure GitHub Pages to publish the root of the selected branch. The included `.nojekyll` file preserves the static files. Relative asset URLs work under a project repository path; hash routes do not require server rewrites. Enable HTTPS on the published site.

## Files

- `index.html`: document shell, font preloads, security policy.
- `app.js`: navigation, layout rendering, and motion.
- `case-pages.js`: the three case studies and overview details.
- `style.css`: responsive layouts and typography.
- `assets/images`, `assets/icons`, `assets/videos`, `assets/fonts`: only referenced runtime media, plus the required font license.

The assets folder contains no design reference screenshots or unused source images. Case-study screenshots and persona images remain because they are published content. Images use WebP, fonts use WOFF2, and videos use compressed H.264 MP4. The original editing project and uncompressed assets are not included.

## Checks performed

- JavaScript syntax, seven page templates, local media paths, and three hero-first case-study openings.
- Browser checks for seven routes, image loading, video readiness, desktop navigation, mobile card opening, portrait-tablet stacking, and persona arrow scrolling.
- All three case-study text bodies match the editing version after layout changes.
- Static security checks for exposed key patterns, executable embedded markup, SVG scripts/event handlers, unsafe URL schemes, external-script dependencies, and new-tab link protection.
- A restrictive Content Security Policy allows local scripts/fonts/images/videos, blocks network connections, plugins, and form submissions. Inline styles remain allowed for the existing animation/layout behavior; inline scripts and eval are not allowed. External links use opener protection.

No issues were detected in these checks. This is a static-code and local-browser review, not a penetration test or a guarantee of security. Hosting configuration and third-party destination sites are outside this package's audit. Configure framing protection and other response headers at the host if supported; GitHub Pages does not provide arbitrary custom response headers through these files.

## Two source links awaiting destinations

The source content did not supply destinations for **View Live Product** in Kriyam and **View MVP Prototype** in BUSEit. Their labels are preserved, marked disabled, and do not trigger navigation. Add verified destinations in `case-pages.js` and remove their `aria-disabled` and `tabindex` attributes when ready. Other supplied external destinations are retained; external service availability was not comprehensively tested.

## Licenses

Bundled Google Sans Flex fonts retain their SIL Open Font License in `assets/fonts/OFL.txt`. Portfolio copy, artwork, and third-party brand marks retain their respective ownership; no new license is granted for those materials.
