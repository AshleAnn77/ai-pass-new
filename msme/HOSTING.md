# Hosting AI-PASS Publicly

The AI-PASS demo is a static website. It does not need a backend server.

The demo uses browser APIs such as IndexedDB and SHA-256 hashing. These work best on `https://` public hosting or `localhost` during development.

## Fastest Public Demo

Use Netlify Drop:

1. Open `https://app.netlify.com/drop`
2. Drag this project folder into the page.
3. Copy the public website link Netlify gives you.

## Recommended For College Submission

Use GitHub Pages:

1. Create a GitHub repository named `ai-pass-demo`.
2. Upload `index.html` and `.nojekyll`.
3. Go to repository **Settings > Pages**.
4. Select **Deploy from a branch**.
5. Choose branch **main** and folder **/root**.
6. Save.

Your public website will look like:

```text
https://your-username.github.io/ai-pass-demo/
```

## Files Required

Only these are required for the public website:

- `index.html`
- `.nojekyll`

The markdown files are only for your notes and presentation.
