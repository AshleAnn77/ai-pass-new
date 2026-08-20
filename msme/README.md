# AI-PASS One-Day Demo

This is a dependency-free browser demo for the AI-PASS proof-of-concept pipeline. The current version uses a neo-brutalist dashboard style inspired by the provided references and replaces emoji navigation with inline SVG icons.

1. Register product
2. Generate product identity and QR-style access code
3. View the Digital Product Passport
4. Verify a genuine or counterfeit product image
5. Show lifecycle history
6. Show a hash-chained tamper-evident ledger

## Run On Any PC

Open `index.html` in a browser.

No install step is required.

You can copy this folder to another computer and open `index.html`. For the best result, use VS Code Live Server or any local web server, because the demo uses browser database storage and crypto APIs.

## Database

The demo uses **IndexedDB**, the browser's built-in database. It stores:

- Product registration data
- Lifecycle events
- Data used to render the hash-chained ledger

This keeps the demo public-website friendly without needing Python, Streamlit, Supabase, or a backend server.

## Make It A Public Website

This project is ready to publish as a static website. You only need these files:

- `index.html`
- `.nojekyll`

### Option 1: GitHub Pages

1. Create a GitHub account if you do not already have one.
2. Create a new repository, for example `ai-pass-demo`.
3. Upload `index.html` and `.nojekyll` to the repository.
4. Open the repository **Settings**.
5. Go to **Pages**.
6. Under **Build and deployment**, choose:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/root**
7. Click **Save**.
8. GitHub will give you a public link like:

```text
https://your-username.github.io/ai-pass-demo/
```

### Option 2: Netlify

1. Go to `https://app.netlify.com/drop`.
2. Drag and drop the project folder.
3. Netlify will instantly create a public website link.

This is the fastest option for a demo.

### Option 3: Share Offline

Zip the folder and send it to someone. They can extract it and open `index.html` in Chrome, Edge, or Firefox.

## Suggested Demo Script

1. Start on **Overview** and explain the product trust pipeline.
2. Open **Register** and click **Save Product**.
3. Open **Passport** and click **View Passport**.
4. Open **Authenticate** and click **Genuine Sample**.
5. Click **Counterfeit Sample** to show the failed verification.
6. Open **Lifecycle**, add one dummy repair event, and show that it persists.
7. Open **Ledger** and explain that the MVP uses SHA-256 hash chaining now, while a permissioned blockchain can be added in the full prototype.

## Honest Scope

This MVP demonstrates the pipeline and core idea. It does not claim production NFC, Hyperledger, trained AI watermark detection, or a full carbon accounting system.
