<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/1Q6RGbIMQPI_3Xf9GHorkqmMLuHvzWkJw

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

## Deploy to Firebase Hosting

Sign in to the Firebase CLI with an account that can deploy to `smart-invoice-16f95`, then build and deploy the app:

```bash
firebase login
npm run build
firebase deploy --only hosting --project smart-invoice-16f95
```

The app is deployed to https://smart-invoice-16f95.web.app/. This deploys Hosting only; it does not deploy Firestore or Storage rules.
