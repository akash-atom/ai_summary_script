# ai_summary_script

## Project Overview

Custom JavaScript for a Webflow page, published to npm as `@aw-webflow/ai_summary_script` and consumed on the live site via the jsDelivr CDN.

## Code Conventions

- All code in `script.js` must use `var` and ES5 syntax for maximum browser compatibility.
- Avoid `let`, `const`, arrow functions, template literals, destructuring, and other ES6+ features unless they are transpiled.
- Target legacy browsers — the script runs directly in the user's browser via a CDN-served bundle.

## Deployment

1. Push the changes to GitHub.
2. Bump the version in `package.json`.
3. Run `npm publish --access public` to publish the scoped package to npm.
4. jsDelivr automatically serves the new version at:
   `https://cdn.jsdelivr.net/npm/@aw-webflow/ai_summary_script@<version>/script.min.js`
5. Update the `<script>` tag in Webflow to reference the new version.
