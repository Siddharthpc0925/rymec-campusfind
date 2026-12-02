# CampusFind — Smart Student Lost & Found Portal

A full-stack mini project that replaces informal campus messages and notice boards with a modern, searchable Lost & Found portal featuring **real-time live card preview**, **smart auto-matching**, and **Vercel serverless API**.

## Features
- **Modern Dark & Light Theme**: Glassmorphic responsive UI with instant theme switching.
- **Live Filling & Real-Time Card Preview**: Watch your item card update live as you type, with instant photo resizing.
- **Smart Auto-Matching**: Automatically compares Lost vs. Found items by category, location, and keywords to suggest percentage matches—even while typing!
- **Instant Search & Multi-Filters**: Filter by status (`Lost`, `Found`, `Reunited`), category, campus location, urgency, and search keywords.
- **Claim & Reunite Workflow**: Verify ownership and mark items as Reunited.
- **CSV Export**: Download all portal records as a CSV file.
- **Dual-Mode Storage**:
  - **Cloud Sync (Live)**: Powered by Vercel Serverless Functions (`/api/items`).
  - **Local Demo Mode**: Automatically falls back to `localStorage` when opened locally without a backend server.

## Tech Stack
- **Frontend**: HTML5, CSS3, Vanilla JavaScript (zero build step)
- **Backend**: Vercel Serverless Functions (`api/items.js`)

## Free Live Hosting (Vercel)
1. Push this folder to a GitHub repository.
2. Log in to [Vercel](https://vercel.com) with GitHub (Free Hobby plan).
3. Click **Add New... -> Project** and import your GitHub repository.
4. Vercel auto-detects `vercel.json` (`outputDirectory: "public"`) and `api/items.js`. Click **Deploy**!
