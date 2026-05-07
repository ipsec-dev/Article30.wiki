# Production Deployment

The reference deployment is Docker Compose, but exposing this app to untrusted networks requires additional hardening that the compose file alone does NOT provide.

## Full Docker (production)

Plain `docker compose up` IS the prod stack - no override file auto-loads, no wrapper script needed. The dev overlay (`dev/compose.yml`) is opt-in.

1. Copy the prod env template and fill in secrets:

   ```bash
   cp .env.prod.example .env.prod
   # Edit .env.prod and set DB_PASSWORD, REDIS_PASSWORD, SESSION_SECRET,
   # AUDIT_HMAC_SECRET, S3_*, SMTP_*, and the CORS_ORIGIN / FRONTEND_URL
   # / NEXT_PUBLIC_API_URL placeholders.
   ```

2. Build and start the prod stack:

   ```bash
   docker compose --env-file .env.prod up -d --build
   ```

3. (First-time only) seed reference data:

   ```bash
   docker compose --env-file .env.prod exec backend pnpm seed
   ```

## Pulling release images

Each tagged release publishes multi-arch (`linux/amd64` + `linux/arm64`) images to GitHub Container Registry. Pull the most recent release with:

```bash
docker pull ghcr.io/ipsec-dev/article30/backend:latest
docker pull ghcr.io/ipsec-dev/article30/frontend:latest
```

To pin to a specific release, use the SemVer tag - exact, major.minor, or major:

```bash
docker pull ghcr.io/ipsec-dev/article30/backend:1.2.3   # exact patch
docker pull ghcr.io/ipsec-dev/article30/backend:1.2     # latest patch of 1.2.x
docker pull ghcr.io/ipsec-dev/article30/backend:1       # latest of 1.x.x
```

See [Contributing - Releases](Contributing#releases) for how releases are produced.

## Recovering a forgotten password

This section is the **fallback path when email isn't an option**: `SMTP_ENABLED=false`, delivery is broken, or the forgetful user is the sole admin. For the standard SMTP-on flows, see [Authentication - Forgotten password](Authentication#forgotten-password). Pick the path that matches your situation:

| Situation | Path |
| --- | --- |
| Forgetful user is not an admin, OR there are 2+ admins | Another admin issues the reset from `/users` |
| Sole admin forgot their password (admin-reset of self returns 403) | CLI recovery from the backend host |
| No backend host access AND only one admin | Locked out - restore from backup |

**Admin-issued reset by another admin:** A second admin signs in, opens `/users`, clicks **Reset password** next to the target user, and copies the one-time reset URL the dialog displays. The URL is valid for 60 minutes. The admin shares it out-of-band (chat, in person, sealed envelope). When the target user opens it, they pick a new password via the normal `/reset-password` page. This works regardless of SMTP state - the URL is always returned to the calling admin. **Requires at least one other admin** - admins cannot reset their own password via this endpoint.

**CLI recovery (sole-admin scenario or no other admin available):** Run from the backend host with shell access:

```bash
# Token mode - prints a reset URL. Works with SMTP on or off.
pnpm --filter backend password:reset --email admin@example.com

# Direct mode - sets the password immediately and destroys all sessions for that user.
pnpm --filter backend password:reset --email admin@example.com --password "NewStrongPass12"
```

Direct mode validates against the same password policy as the signup form (12–128 characters, at least two of: lowercase, uppercase, digit, symbol) and requires `DATABASE_URL` + `REDIS_URL` to reach the running stack.

**Resilience tip:** After initial bootstrap, invite a secondary admin from `/users` (Invite user → role: ADMIN) and store its credentials somewhere safe (password manager, sealed envelope). If the primary admin loses access, the secondary admin can reset them via `/users` without needing shell access to the server.
