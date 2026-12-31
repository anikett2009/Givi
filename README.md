# GIVI

**Watch. Understand. Discover.**  
A dark, minimal video discovery interface with YouTube search and embedded playback.

Founder credit: **Aniket**

## Pages

- Home — GIVI landing page and topic shortcuts
- Search — live YouTube video search
- Watch — official YouTube embed and reserved areas for transcript, AI summary, and highlights
- Channel — channel details placeholder
- History — locally stored watch history
- Settings — privacy and API notes

## Run locally

1. Install Node.js 20 or later.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Copy `.env.example` to `.env`.
4. Create a project in Google Cloud Console, enable **YouTube Data API v3**, create an API key, and put it in `.env`:
   ```env
   VITE_YOUTUBE_API_KEY=your_key_here
   ```
5. Start:
   ```bash
   npm run dev
   ```

## Deploy on GitHub Pages

1. Create a new GitHub repository named `givi`.
2. Upload/push all files in this project to the repository.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **GitHub Actions**.
5. Add a repository Actions variable named `VITE_YOUTUBE_API_KEY` with your API key (Settings → Secrets and variables → Actions → Variables).
6. The included workflow builds and deploys the site. Open the Pages URL shown in Settings → Pages.

> Important: Vite client-side environment variables are included in the public browser bundle. Treat this API key as public: restrict it to your website's HTTP referrers and set API quotas. For stronger protection, move API requests behind a backend. Do not commit `.env`.

## Current implementation notes

- Search uses the official YouTube Data API v3.
- Playback uses YouTube's official privacy-enhanced embedded player.
- GIVI does not download or re-host YouTube videos.
- Captions are available only when YouTube exposes them in the player. Automatic transcript extraction is not implemented.
- AI summary and smart highlights are UI placeholders. To implement them, add a backend that obtains captions through a permitted source and calls an AI service without exposing private credentials in the browser.
- Follow YouTube API Services Terms, branding requirements, and developer policies.

## Build

```bash
npm run build
```
