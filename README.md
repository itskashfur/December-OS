# December OS — Personal Discipline System

A responsive, installable-style web app built with HTML, CSS and vanilla JavaScript.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a modern browser. For PWA/service-worker functionality, run it through a local static server (for example `python -m http.server 8000`) and visit `http://localhost:8000`.
3. Data is saved in that browser using localStorage. Export a JSON backup regularly.

## Deploy to Netlify
1. Create a GitHub repository and upload the contents of this folder.
2. In Netlify, choose **Add new site → Import an existing project** and connect the repository.
3. Build command: leave blank. Publish directory: `.`.
4. Deploy. You can also drag the folder into Netlify Drop.
5. Open the deployed HTTPS URL on your phone and choose **Add to Home Screen** / **Install app**.

## Enable cloud sync (Supabase)
Without this setup, data is local to one browser/device. Cloud sync is optional but required for the same account/data to follow you across devices.

1. Create a Supabase project.
2. Open SQL Editor and run the contents of `supabase-schema.sql`.
3. In Project Settings → API, copy the Project URL and anon/publishable key (never use the service-role key in a browser).
4. In the app, open **Settings & sync**, paste URL and anon key, then click **Connect cloud configuration**.
5. Create an account or sign in with the same email/password on each device.

### Important sync behaviour
This starter stores the app data as one JSON document per user. It is suitable for a personal tracker. Avoid editing the same account on multiple devices simultaneously; the most recent full-document sync can overwrite a newer change from another device. Export backups periodically. For a larger multi-user product, move to normalized tables and conflict-aware sync.

## Included tracking
Daily measurements and habits; five prayers and spiritual routines; fitness/workout log; meal calories/macros; schedule; projects and learning; reading summaries; screen-time logs; income and expenses; journal; analytics; export/import.

## Limitations
- Phone/social media time is entered manually. Browsers cannot silently read usage statistics from other apps.
- No automatic calorie database, wearable integration, or push reminders are included.
- This is a personal-use starter app, not a medical or financial product.
