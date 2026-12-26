# Wedding Invitation Website

An animated, mobile-friendly wedding invitation in Arabic, where guests can see the schedule, leave a message and share their photos and videos.

**Live site:** https://sara-mohamed-wedding.vercel.app

## Features

- Animated hero section with floating particles
- Countdown to the wedding day
- Event schedule
- Guestbook that saves messages to a Google Sheet
- Photo and video uploads to Google Drive
- Gallery of the shared media

## Tech stack

- **Frontend:** React 19, Vite, GSAP, Lucide icons
- **Backend:** Vercel serverless functions with the Google Drive API, and Google Apps Script for the guestbook
- **Hosting:** Vercel

## Technical decisions

- **Direct uploads.** The server only creates a Google Drive upload session, and the browser sends the file straight to Drive. Large videos don't pass through the serverless function.
- **Lighter effects on mobile.** The background blur was reduced after it caused a rendering bug on iOS Safari.

## Getting started

```bash
npm install
npm run dev
```

The upload and gallery endpoints run on Vercel and need these environment variables:

```env
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REFRESH_TOKEN=
VITE_DRIVE_IMAGES_FOLDER_ID=
VITE_DRIVE_VIDEOS_FOLDER_ID=
```
