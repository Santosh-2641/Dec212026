# BusinessOS — Business Management Dashboard

A static, browser-based business dashboard built with HTML, CSS and vanilla JavaScript. Chart.js and Lucide are loaded from public CDNs.

## Deploy to Vercel

### Option 1: Vercel website
1. Extract this ZIP file.
2. Visit https://vercel.com/new and sign in.
3. Choose **Deploy** / **Import** and upload or import the extracted project folder using your preferred Git provider.
4. Framework preset: **Other**.
5. Build command: leave blank.
6. Output directory: `.` (project root).
7. Click **Deploy**.

### Option 2: Vercel CLI
Install Node.js, then run:

```bash
npm i -g vercel
cd business-dashboard
vercel
```

Follow the prompts. For production deployment, run `vercel --prod`.

## Run locally
Open `index.html` in a modern browser. An internet connection is needed for Chart.js and Lucide CDN assets.

## Data and privacy
Records are stored in the current browser's LocalStorage. They are not automatically synchronized between devices or users. Clearing browser site data can remove saved records, so export CSV backups regularly. The included sample records are demo data.
