# @aw-webflow/ai_summary_script

Custom JavaScript for a Webflow page.

## Usage via jsDelivr CDN

Add the following `<script>` tag to your Webflow page (replace `<version>` with the published version):

```html
<script src="https://cdn.jsdelivr.net/npm/@aw-webflow/ai_summary_script@<version>/script.min.js"></script>
```

Example:

```html
<script src="https://cdn.jsdelivr.net/npm/@aw-webflow/ai_summary_script@1.0.0/script.min.js"></script>
```

## Deployment Workflow

1. Push changes to GitHub.
2. Bump the version in `package.json`.
3. Publish to npm:
   ```bash
   npm publish --access public
   ```
4. Update the `<script>` tag in Webflow to point at the new version on jsDelivr.

## Local Development

```bash
npm install
npm start
```

`npm start` runs Parcel against `script.js` for local development.
