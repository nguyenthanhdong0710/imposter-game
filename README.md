# Party Games

Party Games is a social party web app built with Next.js, React, PartyKit, and MongoDB. It includes both online multiplayer experiences and offline party games for local play.

## Current games

| Game | Mode | Description |
| --- | --- | --- |
| Find the Imposter | Online | A real-time multiplayer game where players try to identify the imposter in a group. |
| Find the Imposter | Offline | A local version of the same game that can be played on one device. |
| Matchsticks | Offline | A simple party game where players draw matches and try to avoid losing. |

## Local development

### Prerequisites

- Node.js 18+ 
- npm
- A MongoDB instance
- A Gemini API key (required for the Find the Imposter game and other AI-assisted content features)

### Install dependencies

```bash
npm install
```

### Environment variables

Create a `.env.local` file and configure the following variables:

```bash
MONGODB_URI=your_mongodb_connection_string
SYSTEM_PASSWORD=optional_admin_password
GEMINI_API_KEY=your_gemini_api_key
CRON_SECRET=optional_cron_secret
NEXT_PUBLIC_APP_URL=http://localhost:3090
```

### Run locally

Start both the Next.js app and the PartyKit server together:

```bash
npm run dev:all
```

This will run:

- Next.js on http://localhost:3090
- PartyKit for real-time multiplayer support

You can also run them separately:

```bash
npm run dev
npm run dev:party
```

## Deployment

### Deploy the web app

The frontend is a standard Next.js application and can be deployed to Vercel or any Node.js hosting provider.

Recommended steps:

1. Push your code to GitHub.
2. Import the repository in Vercel.
3. Set the same environment variables as above in the Vercel project settings.
4. Deploy.

### Deploy the PartyKit server

The realtime game server is managed by PartyKit.

```bash
npm run deploy:party
```

Make sure your PartyKit deployment has the same environment variables configured, especially:

- `MONGODB_URI`
- `GEMINI_API_KEY`
- `NEXT_PUBLIC_APP_URL`

## Project structure highlights

- `app/` contains the Next.js pages and routes
- `components/` contains UI components for the games
- `party/` contains the PartyKit server implementation
- `lib/` contains shared helpers, MongoDB connection logic, and utilities

## Notes

The online Find the Imposter game uses PartyKit for live room connections, while the offline versions are fully self-contained. If you want to expand the project, the current structure makes it straightforward to add more party games and new multiplayer modes.
