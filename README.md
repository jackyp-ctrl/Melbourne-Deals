# Tonight — Melbourne Deals

A weekly dispatch of food & drink deals across Richmond, Abbotsford and the Melbourne CBD. Built on Next.js, data lives in a Google Sheet.

## Quick start

```bash
npm install
npm run dev
```  

Open http://localhost:3000

## Connecting your Google Sheet

You have two options:

**Option A — paste it in the UI (easiest).** Once the site is running, click "Connect sheet" in the top-right and paste your published CSV URL. It's saved to your browser only.

**Option B — hardcode it (recommended once you're sure).** Open `app/page.jsx` and find the `SHEET_CSV_URL` constant near the top. Paste your URL between the quotes. Re-deploy.

### Setting up the sheet itself

1. Create a new Google Sheet with these column headers in row 1 (exact spelling):
   - **Venue** · **Suburb** · **Description** · **Days** · **Types** · **Headline**
2. Add one row per deal. Comma-separate multiple values in *Days* and *Types*.
3. **File → Share → Publish to web** → choose **Comma-separated values (.csv)** → **Publish**.
4. Copy that URL (ends in `/pub?output=csv`).

## Deploying

See `DEPLOY.md` for the full step-by-step.

## Editing deals after launch

Just edit your Google Sheet. Visitors see changes on next page refresh.
