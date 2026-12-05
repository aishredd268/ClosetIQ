# ClosetIQ – Your wardrobe. Your style.

A static, no-backend digital wardrobe app (white & sage green theme). This is the **sample/preview build**:
a single-page app with Dashboard, My Closet, Outfit Studio, Calendar, Discover, Insights and Settings.

## Run locally
    npm install
    npm run dev

## Build
    npm run build      # output in /dist

## Deploy (GitHub + Vercel)
1. `git init && git add . && git commit -m "ClosetIQ"`
2. Create an empty GitHub repo, then `git remote add origin <url> && git push -u origin main`
3. On vercel.com choose "Add New → Project", import the repo. Framework: Vite. Build: `npm run build`. Output: `dist`.

## Current limitations (honest notes)
- Data lives in memory only and resets on refresh in this preview build.
- Photo upload is disabled (shown as a placeholder).
- Insights use CSS bars instead of Recharts; navigation uses hash routing.
- Planned next: LocalStorage + IndexedDB persistence, JSON import, React Router, Recharts, componentised folders.

## Privacy
No accounts, no server, no tracking. Each browser would hold its own wardrobe; nothing syncs between devices.
