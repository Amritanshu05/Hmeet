# HMeet

HMeet is a modern video conferencing web app built with Next.js, Clerk, and Stream Video. It allows users to sign in, create instant or scheduled meetings, join meetings with a link, and review previous or upcoming calls in a polished dashboard experience.

## Overview

This project combines:

- Next.js App Router for the UI and routing
- Clerk for authentication and route protection
- Stream Video SDK for real-time meeting creation and call management
- Tailwind CSS for styling
- TypeScript for type safety

## Features

- Secure sign in and sign up with Clerk
- Instant meeting creation
- Scheduled meeting setup with date/time selection
- Join meeting by link
- Personal meeting room flow
- Upcoming, previous, and recording views
- Protected route middleware for authenticated access only
- Responsive UI for desktop and mobile layouts

## Tech Stack

- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- Clerk Auth
- Stream Video SDK
- Radix UI utilities

## Project Structure

```text
.
├── public/
│   ├── icons/
│   └── images/
├── src/
│   ├── actions/
│   │   └── stream.actions.ts
│   ├── app/
│   │   ├── (auth)/
│   │   ├── (root)/
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   ├── constant/
│   ├── hooks/
│   ├── lib/
│   ├── middleware.ts
│   ├── providers/
│   │   └── StreamClientProvider.tsx
│   └── ...
├── components.json
├── next.config.mjs
├── package.json
├── postcss.config.mjs
├── tailwind.config.ts
├── tsconfig.json
├── README.md
└── bun.lockb
```

## Prerequisites

Before running the app, make sure you have:

- Node.js 18+
- npm, pnpm, yarn, or bun
- A Clerk project with API keys
- A Stream.io project with API keys

## Environment Variables

Create a `.env.local` file in the project root with the following values:

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
NEXT_PUBLIC_STREAM_API_KEY=your_stream_api_key
STREAM_SECRET_KEY=your_stream_secret_key
NEXT_PUBLIC_BASE_URL=http://localhost:3000
```

You can find these values in your:

- Clerk dashboard: API Keys
- Stream dashboard: API Keys / credentials

## Installation

```bash
npm install
```

Or with another package manager:

```bash
pnpm install
# or
yarn install
# or
bun install
```

## Running the App

Start the development server:

```bash
npm run dev
```

Then open:

```text
http://localhost:3000
```

## Production Build

```bash
npm run build
npm run start
```

## Linting

```bash
npm run lint
```

## Authentication and Authorization

The app uses Clerk middleware to protect routes such as:

- `/`
- `/upcoming`
- `/previous`
- `/recordings`
- `/personal-room`
- `/meeting/*`

Users must be signed in before they can access meeting-related pages.

## Meeting Flow

The app allows users to:

1. Sign in or sign up
2. Create a new instant meeting or schedule one
3. Join a meeting using an invite link
4. Use a personal room if needed
5. Review call history and recordings from their dashboard

## Notes

- The app expects `NEXT_PUBLIC_BASE_URL` to match the live app URL so meeting links resolve correctly.
- Stream token generation is handled in `src/actions/stream.actions.ts`.
- The Stream client is initialized in `src/providers/StreamClientProvider.tsx`.

## License

This project is for personal and learning use unless a specific license is added by the repository owner.

## Useful References

- [Next.js Documentation](https://nextjs.org/docs)
- [Clerk Documentation](https://clerk.com/docs)
- [Stream Video Documentation](https://getstream.io/video/docs/)
