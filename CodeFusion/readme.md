# VoiceIT — Civic Grievance Reporting Platform (CodeFusion Hackathon)

Full-stack civic issue reporting and tracking platform built during the **CodeFusion** hackathon using **Next.js 14 (App Router)**, **NextAuth.js** (Google & GitHub OAuth), **MongoDB / Mongoose**, and **Tailwind CSS**.

📄 **Pitch Deck:** [`PackAByte.pdf`](./PackAByte.pdf)

---

## Key Features
- **OAuth & User Provisioning:** Google and GitHub sign-in via NextAuth with automatic MongoDB user creation and real-time username availability checks (`/api/check-username`).
- **Categorized Civic Reporting:** 7 issue categories (`waste-drainage`, `road`, `electricity`, `community`, `transport`, `water`, `other`) with pincode-based filtering.
- **Media Upload Pipeline:** Client-side `1000:384` banner image cropping (`react-easy-crop`) and multi-file attachment submission (`/api/issue`).

## Local Setup
```bash
cd grievance
npm install
# Configure MONGODB_URI, NEXTAUTH_SECRET, GOOGLE_ID/SECRET, GITHUB_ID/SECRET in .env.local
npm run dev
```
