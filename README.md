# slek

A Slack-like chat app: channels, invites and real-time messaging, with a Quasar client and an AdonisJS server.

![Quasar](https://img.shields.io/badge/Quasar-2-1976D2?logo=quasar&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)
![Vuex](https://img.shields.io/badge/Vuex-4-4FC08D)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![AdonisJS](https://img.shields.io/badge/AdonisJS-5-5A45FF?logo=adonisjs&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socketdotio&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

## What is this

"slek" is a Slack-style chat application built for the WPWA course at FIIT STU. Users register, join public or private channels and exchange messages in real time.

The repository holds both parts of the app:

- `client/`: Quasar (Vue 3) front end with Vuex and socket.io-client, set up for PWA use
- `server/`: AdonisJS 5 REST + Socket.IO back end with Lucid ORM and PostgreSQL

## Features

- Registration, login and logout with token-based authentication
- Public and private channels; create, join, leave and delete channels
- Real-time messaging over Socket.IO, with message history loading and paging
- Typing indicators
- Channel invites that can be accepted or declined
- Moderation actions: kick, revoke and a member status of active, kicked or banned
- User presence status: online, offline or do not disturb
- Channel member list

## Tech stack

- Client: Quasar 2, Vue 3, Vuex, Vue Router, Axios, socket.io-client, TypeScript
- Server: AdonisJS 5, Lucid ORM, PostgreSQL (`pg`), `@ruby184/adonis-socket.io`, argon2 password hashing

## Project structure

```
client/
  src/components/   # chat bubbles, channel list, modals, login/register forms
  src/pages/        # ChatPage
  src/store/        # Vuex modules: auth, channels, invites
  src/services/     # API and socket services
  src-pwa/          # service worker
server/
  app/Controllers/  # Http (auth, channels, invites, user) and Ws (messages, invites)
  app/Models/       # User, Channel, Message, Invite, Kick
  database/         # migrations and seeders
  start/            # routes.ts, socket.ts
```

## Run locally

Requires Node.js and a running PostgreSQL instance.

Server:

```bash
cd server
npm install
cp .env.example .env     # set PG_HOST, PG_PORT, PG_USER, PG_PASSWORD, PG_DB_NAME
node ace migrate:run
node ace db:seed         # optional: example user and channels
npm run dev              # http://localhost:3333
```

Client:

```bash
cd client
npm install
npx quasar dev           # http://localhost:8080
```

In development the client talks to `http://localhost:3333` by default. Set the `API_URL` environment variable to point it elsewhere.

## Course

Project for the WPWA course at FIIT STU.
