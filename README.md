# Grandmaster Chess — Render + Supabase online starter

This project integrates the existing Grandmaster Chess interface with Supabase email/password authentication and a Node/Socket.IO multiplayer server.

## Included in this build
- Supabase Auth email/password sign-up and login (passwords are not stored in the app database).
- Server-verified bearer tokens for API requests and WebSocket connections.
- PostgreSQL profiles, four rating pools, games, friendships and puzzle-attempt tables with row-level security.
- Owner role check enforced on the server using both the database role and a private `OWNER_EMAIL` environment variable.
- Rapid matchmaking and server-side legal move validation with chess.js.
- Render-compatible Node service and health endpoint.

## Important limitations
This is an integrated development build, not a finished production chess service. Matchmaking currently runs in memory on one server instance; disconnect recovery, clocks, resign/draw actions, anti-abuse/rate limiting, atomic rating updates, tournament features, and complete Owner moderation APIs still need work. Do not describe games as rated until the transactional rating system is implemented. Do not deploy multiple server instances with the in-memory queue.

## 1. Create Supabase project
1. Create a project at https://supabase.com.
2. Open SQL Editor and run `supabase/migrations/001_schema.sql`.
3. In Authentication settings, enable Email + Password and email confirmation.
4. Copy Project URL, anon/public key, and service-role key. The service-role key is secret and belongs only in Render environment variables.

## 2. Create the Owner account
1. Register your chosen private email through the website after deployment, then confirm it.
2. In Supabase SQL Editor, promote that exact account:

```sql
update public.profiles
set role = 'owner'
where id = (select id from auth.users where lower(email) = lower('YOUR_OWNER_EMAIL'));
```

3. Set `OWNER_EMAIL` to the same private email in Render. The Owner interface is only shown after the API verifies both checks. Never add an Owner password to source code or SQL.

## 3. Deploy to Render
1. Push the contents of this project folder to a private GitHub repository.
2. In Render, create **New + → Web Service**, connect the repository, and set Root Directory to `grandmaster-online` only if the repository contains the parent folder; otherwise leave it blank.
3. Runtime: Node. Build command: `npm install`. Start command: `npm start`.
4. Add environment variables:
   - `SUPABASE_URL`
   - `SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_ROLE_KEY` (secret)
   - `OWNER_EMAIL` (private)
   - `APP_ORIGIN` = your Render `https://....onrender.com` address
   - `NODE_VERSION` = `20`
5. Deploy. Test `https://YOUR-SERVICE.onrender.com/api/health` and confirm it returns `{ "ok": true }`.

## 4. Before public launch
Add database-backed matchmaking (or Redis), persistent game state/reconnect, clocks, resign/draw/timeout, transactional Elo calculations, moderation endpoints, account recovery/email templates, rate limits, logging, backups, and security review. Also configure Supabase Auth's Site URL and redirect URLs to your Render domain.

## Local development
Copy `.env.example` to `.env`, fill the variables, then run `npm install` and `npm start`. Keep `.env` out of Git. `.gitignore` excludes it.
