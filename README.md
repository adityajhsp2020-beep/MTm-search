# MTM Search — starter app

This is a working starter project for an MTM Search website/PWA.

## Important limits
- It is **not** a Google-scale independent search engine yet.
- With no API key, Web search uses DuckDuckGo Instant Answer API only. That service returns limited instant answers/related topics, not a complete list of web pages.
- Full Web, Images, Videos and News results require a Search API key. This project is wired for Brave Search API.
- Keep the API key on the server in `.env`. Never put it in browser JavaScript or publish it.

## Run on a computer
1. Install Node.js 20 or newer.
2. Extract this ZIP and open a terminal in the `mtm_search_app` folder.
3. Run `npm install`.
4. Copy `.env.example` to `.env`.
5. Optional: add your Brave Search API key to `BRAVE_SEARCH_API_KEY` in `.env`.
6. Run `npm start`.
7. Open `http://localhost:3000`.

## Android
This is a mobile-friendly Progressive Web App (PWA). After deploying it to a website with HTTPS, open that website in Chrome on Android and choose **Install app** or **Add to Home screen**. This creates an installable web app; it is not a signed Play Store APK.

## Deploy
Deploy the Node app to a Node.js hosting provider that supports environment variables and HTTPS. Set `BRAVE_SEARCH_API_KEY` in the hosting dashboard. Check the provider's current pricing and the search API's current plans/limits before launch.

## Before public launch
Add a privacy policy, terms, abuse/spam controls, rate limiting, analytics with consent where required, error monitoring, and API usage limits. Review search provider licensing, attribution, and display requirements.
