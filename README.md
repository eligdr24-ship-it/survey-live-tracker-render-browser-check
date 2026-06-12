# Survey Live Tracker - Render Ready v4

This version is ready for a fresh GitHub repo and Render Web Service.

## New in this version
- Uses a browser-style checker for Google Maps links.
- Follows redirects and waits for the page to render.
- Marks links as **Not Live** when the visible page includes phrases like:
  - This review is no longer available
  - Review is no longer available
  - No longer available
  - Review not found
  - Content unavailable
  - Survey closed / unavailable / expired

## Deploy on Render
1. Create a new GitHub repository.
2. Upload all files from this folder.
3. Create a new Render Web Service.
4. Use the included `render.yaml` or these settings:
   - Build Command: `npm install`
   - Start Command: `npm start`
   - Node Version: 20
5. Add a persistent disk mounted at `/var/data`.

## Important
The first Render build may take longer because it installs the headless browser checker dependencies.
