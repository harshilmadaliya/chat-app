<!-- <p align="center">
  <a href="https://YOUR_LIVE_URL">
    <img
      src="src/app/icon.png"
      alt="OpenTalk Logo"
      width="140"
    />
  </a>
</p> -->

<h1 align="center">OpenTalk — Real-Time Messaging & Friend Chat App</h1>

<p align="center">
  <a href="https://chat-app-rho-bay.vercel.app"><img height="20" src="https://img.shields.io/static/v1?label=status&message=live&color=success" alt="status" /></a>
  <img height="20" src="https://img.shields.io/github/stars/harshilmadaliya/chat-app" alt="stars" />
  <a href="https://x.com/Harshilmadaliya" target="_blank"><img height="20" src="https://img.shields.io/badge/x-Harshilmadaliya-000000" alt="X" /></a>
  <a href="https://linkedin.com/in/harshilmadaliya0" target="_blank"><img height="20" src="https://img.shields.io/badge/linkedin-harshilmadaliya0-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

<div align="center">
  <a href="https://chat-app-rho-bay.vercel.app">Website</a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <a href="https://github.com/harshilmadaliya/chat-app">GitHub</a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <a href="https://x.com/Harshilmadaliya">Twitter</a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <a href="https://github.com/harshilmadaliya/chat-app/issues/new">Issues</a>
  <br />
</div>

<br />

<div align="center">
  <img src="public/demo.gif" alt="OpenTalk Chat Showcase" width="100%" />
</div>

## What is OpenTalk?

OpenTalk is a real-time 1-on-1 messaging web application built with **Next.js 14**, **Upstash Redis**, **Pusher**, and **NextAuth.js**. Sign in with Google, add friends by email, accept or deny incoming friend requests in real time, and exchange instant messages with live unread toast notifications across desktop and mobile.

Live at [**OpenTalk**](https://chat-app-rho-bay.vercel.app).
<!-- 
```bash
npm install          # install dependencies
npm run dev          # start the development server (http://localhost:3000)
npm run build        # build for production
npm run start        # start the production server
npm run lint         # run ESLint
``` -->

## Features

- **Real-time 1-on-1 messaging** — Instant message delivery powered by Pusher WebSockets with auto-resizing text input and formatted timestamps (`HH:mm`)
- **Live unseen message alerts** — Custom clickable toast notifications (`UnseenChatToast`) and sidebar unread badges when new messages arrive in another conversation
- **Friend request workflow** — Add friends by email (validated with Zod + React Hook Form), get live sidebar request count updates, and accept, deny, or remove friends
- **Recent chats overview** — Dashboard home displaying active conversations with each friend's latest message preview
- **Google OAuth & route protection** — Secure authentication via NextAuth.js with Upstash Redis Adapter, JWT sessions, and middleware guarding `/dashboard` routes
- **Responsive desktop & mobile UI** — Fixed desktop sidebar paired with a Headless UI slide-over mobile navigation drawer and skeleton loading states

## Tech Stack

| | |
|---|---|
| **Framework** | Next.js 14.1 (App Router + Pages API for NextAuth) |
| **UI Runtime** | React 18.2 |
| **Language** | TypeScript 5.3 |
| **Styling** | Tailwind CSS 3.4, `@tailwindcss/forms`, `class-variance-authority`, `clsx`, `tailwind-merge` |
| **UI Primitives & UX** | Headless UI (`@headlessui/react`), Lucide React, `react-hot-toast`, `react-loading-skeleton`, `react-textarea-autosize` |
| **Real-Time Engine** | Pusher (`pusher` server SDK + `pusher-js` client SDK) |
| **Database & Adapter** | Upstash Redis (`@upstash/redis` + REST API helper) |
| **Authentication** | NextAuth.js 4.24 (`@auth/upstash-redis-adapter` + Google OAuth) |
| **Forms & Validation** | React Hook Form, Zod (`@hookform/resolvers`), Axios |
| **Utilities** | `date-fns`, `nanoid` |
| **Deployment** | Vercel |



## How Real-Time Messaging & Redis Storage Work

OpenTalk uses Upstash Redis for low-latency data persistence alongside Pusher Channels for real-time fan-out:

- **Redis Data Model (`src/helpers/redis.ts`, `src/lib/db.ts`)**
  - `user:<userId>` & `user:email:<email>` — User profiles managed via `@auth/upstash-redis-adapter`
  - `user:<userId>:friends` — Redis Set storing confirmed friend IDs
  - `user:<userId>:incoming_friend_requests` — Redis Set tracking pending friend requests
  - `chat:<id1--id2>:messages` — Redis Sorted Set (`ZADD` / `ZRANGE`) storing JSON messages ordered by Unix timestamp, using deterministic sorted chat IDs from `chatHrefConstructor`
- **Pusher Real-Time Channels (`src/lib/pusher.ts`)**
  - `chat__<chatId>` (`incoming-message`) — Streams live messages into active chat rooms
  - `user__<userId>__chats` (`new_message`) — Triggers live unread toast popups and sidebar badge counters
  - `user__<userId>__incoming_friend_requests` (`incoming_friend_requests`) — Updates pending request lists and badges instantly
  - `user__<userId>__friends` (`new_friend` / `remove_friend`) — Syncs friend list additions and removals without reloading

## Project Structure

```text
chat-app/
├── public/                                   # Static assets & demo showcase media
├── src/
│   ├── app/
│   │   ├── (auth)/login/page.tsx             # Google OAuth sign-in page
│   │   ├── (dashboard)/dashboard/
│   │   │   ├── add/                          # Add friend by email form & loading state
│   │   │   ├── chat/[chatId]/                # Real-time 1-on-1 chat room & skeleton loader
│   │   │   ├── requests/                     # Incoming friend requests view & loader
│   │   │   ├── layout.tsx                    # Authenticated desktop sidebar + mobile layout shell
│   │   │   └── page.tsx                      # Recent chats overview with last message previews
│   │   ├── api/
│   │   │   ├── friends/
│   │   │   │   ├── add/route.ts              # Send friend request & emit Pusher event
│   │   │   │   ├── accept/route.ts           # Accept request, update Redis sets & notify both users
│   │   │   │   ├── deny/route.ts             # Remove pending incoming friend request
│   │   │   │   └── remove/route.ts           # Remove friend & clear chat history
│   │   │   └── message/send/route.ts         # Validate, persist to Redis sorted set & broadcast message
│   │   ├── globals.css                       # Global Tailwind styles & custom scrollbars
│   │   ├── icon.png                          # App icon
│   │   ├── layout.tsx                        # Root layout with Inter font & Toast provider
│   │   └── page.tsx                          # Root entry (redirects via middleware)
│   ├── components/
│   │   ├── ui/Button.tsx                     # Reusable CVA button with loading spinner
│   │   ├── AddFriendButton.tsx               # Email-validated add-friend form
│   │   ├── ChatInput.tsx                     # Auto-resizing message composer with Enter-to-send
│   │   ├── FriendRequests.tsx                # Live incoming request list with accept/deny actions
│   │   ├── FriendRequestsShow.tsx            # Sidebar link with real-time pending request badge
│   │   ├── Icons.tsx                         # Custom SVG logo & icon registry
│   │   ├── Messages.tsx                      # Real-time message thread with avatars & timestamps
│   │   ├── MobileChatLayout.tsx              # Responsive Headless UI slide-over mobile drawer
│   │   ├── Providers.tsx                     # Global react-hot-toast Toaster wrapper
│   │   ├── SidebarChatList.tsx               # Friend chat list with live unread counts & toast triggers
│   │   ├── SignOutButton.tsx                 # NextAuth sign-out button with loading state
│   │   └── UnseenChatToast.tsx               # Clickable custom toast for incoming messages
│   ├── helpers/
│   │   ├── get-friend-by-id.ts               # Resolves user's friend IDs from Redis into profiles
│   │   └── redis.ts                          # Direct Upstash Redis REST helper (no-store caching)
│   ├── lib/
│   │   ├── validations/
│   │   │   ├── add-friend.ts                 # Zod email schema
│   │   │   └── message.ts                    # Zod message & message array schemas
│   │   ├── auth.ts                           # NextAuth options, Upstash adapter & JWT/session callbacks
│   │   ├── db.ts                             # Upstash Redis client instance
│   │   ├── pusher.ts                         # Pusher server & client instances
│   │   └── utiles.ts                         # cn(), chatHrefConstructor(), and toPusherKey() helpers
│   ├── pages/api/auth/[...nextauth].ts       # NextAuth.js dynamic authentication handler
│   ├── types/                                # TypeScript declarations (db, next-auth, pusher, typings)
│   └── middleware.ts                         # Route protection for /, /login, and /dashboard/*
├── next.config.js                            # Google profile image domain configuration
├── tailwind.config.ts                        # Tailwind CSS setup with @tailwindcss/forms
└── package.json                              # Dependencies & npm scripts
```

## Contributing

Contributions, bug reports, and feature ideas are welcome — feel free to open an issue or submit a pull request.

Where things live:
- **Pages & routes** — `src/app/(auth)/login` and `src/app/(dashboard)/dashboard/` (`add`, `requests`, `chat/[chatId]`)
- **API routes** — `src/app/api/friends/*` and `src/app/api/message/send`
- **Real-time UI components** — `src/components/` (`Messages`, `SidebarChatList`, `FriendRequests`, `MobileChatLayout`)
- **Auth, Redis & Pusher setup** — `src/lib/` and `src/helpers/`

Verify your changes before opening a PR:
```sh
npm run build
npm run lint
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
