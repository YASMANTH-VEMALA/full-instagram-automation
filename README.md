# Instagra - Instagram Clipping Automation Dashboard

Instagra is a self-hosted dashboard for creators, agencies, and clipping teams that need to download Instagram reels, process videos with branding, schedule posts, and publish to Instagram Business or Creator accounts through the official Instagram Graph API.

The project combines a Next.js dashboard with a dedicated background worker. The dashboard handles accounts, channels, scheduling, queue visibility, and authentication. The worker handles the heavy pipeline: `yt-dlp` downloads, `ffmpeg` processing, Supabase Storage uploads, Instagram publishing, retries, and live logs.

## Screenshots

### Clip Composer

Create posts from an Instagram Reel URL, select channels, customize captions, choose scheduling, and control watermark settings.

![Clip Composer](public/screenshots/composer.png)

### Queue Monitor

Track each job through downloading, processing, uploading, publishing, retries, failures, and completion.

![Queue Monitor](public/screenshots/queue.png)

### Channel Management

Connect Instagram accounts, store encrypted access tokens, configure default captions, hashtags, and channel-specific watermarks.

![Channel Management](public/screenshots/channels.png)

### MonsterLab Integration

Track campaign submissions, clip status, views, and earnings when MonsterLab API credentials are configured.

![MonsterLab Dashboard](public/screenshots/monsterlab.png)

## Features

- Multi-channel Instagram publishing for Business and Creator accounts
- Instagram OAuth account connection flow
- Encrypted access token storage using AES-256-GCM
- PostgreSQL-backed queue with atomic job claiming
- Scheduled posting with retry and backoff handling
- `yt-dlp` reel downloading
- `ffmpeg` video processing, scaling, and watermark overlays
- Supabase Storage upload for public video delivery to Instagram
- Live per-post pipeline logs
- MonsterLab campaign submission and status tracking
- Docker-first deployment for web and worker services

## Architecture

```mermaid
flowchart TD
  User[Dashboard User] --> Web[Next.js Web App]
  Web --> DB[(PostgreSQL + Prisma)]
  Web --> MetaOAuth[Instagram OAuth]
  Web --> Supabase[Supabase Storage]

  Worker[Background Worker] --> DB
  Worker --> YTDLP[yt-dlp]
  Worker --> FFMPEG[ffmpeg]
  Worker --> Supabase
  Worker --> Instagram[Instagram Graph API]
  Worker --> MonsterLab[MonsterLab API]

  Instagram --> Published[Published Reel]
```

## Tech Stack

- **Frontend and API:** Next.js App Router, React, TypeScript
- **Database:** PostgreSQL with Prisma ORM
- **Storage:** Supabase Storage
- **Processing:** `yt-dlp` and `ffmpeg`
- **Authentication:** JWT session cookies
- **Deployment:** Docker, Render Blueprint, optional Vercel web deployment

## Environment Variables

Copy the example file and fill in real values:

```bash
cp .env.example .env
```

Required production variables:

```env
DATABASE_URL=
DIRECT_URL=
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
SUPABASE_STORAGE_BUCKET=clips
ENCRYPTION_KEY=
AUTH_SECRET=
APP_URL=
APP_USER_EMAIL=
APP_USER_PASSWORD_HASH=
INSTAGRAM_APP_ID=
INSTAGRAM_APP_SECRET=
INSTAGRAM_REDIRECT_URI=
INSTAGRAM_OAUTH_SCOPES=instagram_business_basic,instagram_business_content_publish
PREFER_SUPABASE_STORAGE=true
VIDEO_RESOLUTION=1080p
VIDEO_CRF=23
```

Generate strong secrets:

```bash
node -e "console.log(crypto.randomBytes(32).toString('hex'))"
```

Generate an admin password hash:

```bash
node -e "const bcrypt=require('bcryptjs'); console.log(bcrypt.hashSync('your-password-here', 12))"
```

## Local Development

Install dependencies:

```bash
npm install
```

Run database migrations:

```bash
npx prisma migrate dev
```

Seed the default admin user:

```bash
npx prisma db seed
```

Start the dashboard:

```bash
npm run dev
```

Start the worker in a second terminal:

```bash
npm run worker
```

Open the app at:

```text
http://localhost:3000
```

## Production Deployment

### Recommended: Render

Render is the simplest target for this project because it supports Docker web services, background workers, and managed PostgreSQL from one `render.yaml` blueprint.

1. Push the repository to GitHub.
2. In Render, create a new **Blueprint** from this repository.
3. Render will read `render.yaml` and create:
   - `instagram-clipper-web`
   - `instagram-clipper-worker`
   - `instagram-clipper-db`
4. Fill all `sync: false` environment variables in the Render dashboard.
5. Set:

```env
APP_URL=https://your-render-web-service.onrender.com
INSTAGRAM_REDIRECT_URI=https://your-render-web-service.onrender.com/api/instagram/oauth/callback
PREFER_SUPABASE_STORAGE=true
```

6. In the Meta developer dashboard, add the same Instagram redirect URI.
7. Run production migrations:

```bash
DATABASE_URL="your-render-db-url" DIRECT_URL="your-render-db-url" npx prisma migrate deploy
```

8. Seed the admin user if needed:

```bash
DATABASE_URL="your-render-db-url" DIRECT_URL="your-render-db-url" npx prisma db seed
```

### Optional: Vercel + Render

You can deploy the Next.js dashboard on Vercel and keep the worker on Render. If you choose this setup:

- Use the same database and Supabase credentials on both platforms.
- Set `APP_URL` and `INSTAGRAM_REDIRECT_URI` to the Vercel production URL.
- Keep `PREFER_SUPABASE_STORAGE=true`; the Vercel web app and Render worker do not share a filesystem.
- Do not run the worker on Vercel unless the worker is redesigned around a queue or workflow platform.

## Useful Commands

```bash
npm run build
npm run lint
npm run worker
npx prisma studio
npx prisma migrate deploy
```

## Security Notes

- Do not commit `.env` files.
- Use a new `ENCRYPTION_KEY` before storing real Instagram tokens.
- Keep `SUPABASE_SERVICE_ROLE_KEY` server-side only.
- Rotate any API key that was ever committed publicly.
- Use a strong admin password hash in production.

## License

Private project. Add a license before distributing publicly.
