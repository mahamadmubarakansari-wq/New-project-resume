# JobConnect AI

A responsive career portal prototype with job discovery, saved and applied roles, profile editing, a resume studio, salary estimates, an interactive learning roadmap, and an admin listing workspace.

## Run the web app

Requirements: Node.js 20.19 or newer.

```powershell
npm install
npm run dev
```

Open the local URL printed by Vite. In demo mode, the application works without an API or database: profile details, saved roles, applications, and browser session state are stored in this browser's local storage. The included example job cards are clearly identified as demo listings, not live openings.

## Enable the API

The optional API provides MongoDB-backed accounts and profiles, verified job listing endpoints, and private resume upload, text extraction, analysis, download, and deletion. It uses bcrypt password hashing, signed expiring JWTs, request validation, upload limits, file signature checks, and owner-scoped resume access.

1. Copy `.env.example` to `.env`.
2. Set `MONGODB_URI` to a MongoDB database and set `JWT_SECRET` to a unique random value of at least 32 characters.
3. Register a user account, then grant administrator privileges through a trusted database administration session (never by public self-registration), for example:

   ```powershell
   mongosh "mongodb://127.0.0.1:27017/jobconnect" --eval 'db.users.updateOne({email:"admin@example.com"}, {$set:{role:"admin"}})'
   ```
4. Start the API in a second terminal:

   ```powershell
   npm run server
   ```

5. Keep Vite running; its development server proxies `/api` requests to the API.

New API accounts cannot grant themselves administrator privileges. New API job listings are unverified and are hidden from public search until an administrator explicitly verifies them. Admin API routes reject accounts without the admin role; the included admin dashboard is a local demo workspace, not a remote user/company analytics console.

## Product and data notes

- Career match scores, resume feedback, and salary ranges are heuristic estimates in this prototype, not a connected generative-AI model or a guarantee of hiring or compensation.
- Demo job cards are illustrative examples, not current openings. Only API listings marked verified are returned by the public jobs endpoint.
- Salary figures in the UI are estimates for demonstration and must not be treated as offers or market research.
- Browser demo profile and activity data can be cleared by removing this site's local storage. Use the API for server-backed account authentication and private document storage.
- The resume endpoint accepts text-readable PDF and DOCX files up to 10 MB. Files are stored privately in MongoDB and are only accessible by their owner (or an administrator for listing management, not resume access).

## Scripts

- `npm run dev` — Vite development server
- `npm run server` — Express API (requires `.env` and MongoDB)
- `npm run build` — production front-end build
- `npm run preview` — preview the production build
