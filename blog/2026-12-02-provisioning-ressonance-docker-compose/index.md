---
slug: provisioning-ressonance-with-docker-compose
title: Delete Your Ressonance Container. Nothing Will Change.
authors: [jlemos]
tags: [docker, open source, websockets, devops]
date: 2026-12-02
description: Self-hosted Ressonance can now provision its admin user and WebSocket apps from your docker-compose.yml, so the container becomes disposable and needs no database volume.
keywords:
  - ressonance self hosted
  - provision websocket apps docker compose
  - reverb docker compose apps
  - pusher self hosted docker
  - stateless websocket server
---

```bash
$ docker compose down
$ docker compose up -d
$ docker compose logs ressonance | grep -E "User|Password|apps"
User: jane@example.com
Password: provided by RESSONANCE_PROVISION_USER_PASSWORD
Default apps installed: 2.
```

The container is gone and so is its database. A new one is up, with the same admin login and the same two WebSocket apps, with the same keys. Every backend that was connected reconnects as if nothing happened.

There is no volume. Everything is in the compose file.

<!-- truncate -->

## What changed

Until now, a self-hosted Ressonance started empty. You opened the dashboard, logged in with a random password from the logs, created your apps and copied each key and secret into your services. To keep any of it, you mounted the SQLite database as a volume, and from then on that file was something you had to back up.

Now the image can **provision** itself. On every start it reads two things from the environment:

1. who the admin is;
2. which apps exist.

It then makes the database match. On an empty database it builds everything, and on an existing one it updates the apps to match the file.

## The whole setup, one block at a time

Here is the compose file behind the terminal session above, split into its parts.

### The usual part

```yaml
services:
  ressonance:
    image: ressonancia/ressonance
    restart: always
    ports:
      - "80:80"     # dashboard
      - "8000:8000" # dashboard API
      - "8080:8080" # WebSocket API, the one your apps talk to
```

Nothing new here. This is the same service from [running Ressonance with Docker](/running-ressonance-with-docker).

### The admin

```yaml
    environment:
      RESSONANCE_PROVISION_USER_NAME: "Jane Operator"
      RESSONANCE_PROVISION_USER_EMAIL: "jane@example.com"
      RESSONANCE_PROVISION_USER_PASSWORD: "${RESSONANCE_ADMIN_PASSWORD}"
```

These three variables replace `admin@ressonance.com` and the random password. The password comes from your shell or a `.env` file next to the compose file. When you set one, Ressonance never prints it: the logs say `provided by RESSONANCE_PROVISION_USER_PASSWORD` instead. That matters when your logs are sent to a third-party log service.

### The apps' secrets

```yaml
      BILLING_APP_KEY: "${BILLING_APP_KEY}"
      BILLING_APP_SECRET: "${BILLING_APP_SECRET}"
      CHAT_APP_KEY: "${CHAT_APP_KEY}"
      CHAT_APP_SECRET: "${CHAT_APP_SECRET}"
```

These are ordinary environment variables. Ressonance doesn't know these names; the apps file below reads them.

### The apps

```yaml
    configs:
      - source: ressonance_apps
        target: /var/www/app/config/ressonance_default_apps.php

configs:
  ressonance_apps:
    content: |
      <?php

      return [
          [
              'app_name' => 'Billing',
              'app_language_choice' => 'Laravel',
              'app_id' => '1000000001',
              'app_key' => env('BILLING_APP_KEY'),
              'app_secret' => env('BILLING_APP_SECRET'),
          ],
          [
              'app_name' => 'Chat',
              'app_id' => '1000000002',
              'app_key' => env('CHAT_APP_KEY'),
              'app_secret' => env('CHAT_APP_SECRET'),
          ],
      ];
```

Docker Compose `configs` with `content` (Compose 2.23.1+) writes a file into the container from text in the compose file. Ressonance looks for its apps at `config/ressonance_default_apps.php`, so we write them there.

Each app is matched by `app_id`. If it doesn't exist it is created; if it does, it is updated to match the file. If someone deleted it from the dashboard, it comes back. In short, the file is the source of truth for the apps it lists.

Prefer a separate file? Mount it with a regular volume and it works the same way. The [provisioning docs](https://docs.ressonance.com/self-hosted/provision) show both.

## Why no volume is needed

A Ressonance database holds three things your setup depends on: the admin login, the apps, and the OAuth clients the dashboard uses. The OAuth clients are always created with the same fixed secrets, and the compose file now describes the other two. So a new database always comes out the same, and the old one isn't worth keeping.

Your container now behaves like the rest of your stack: you can recreate it, deploy it on another host, or start a copy for a test environment, and you get the same Ressonance every time.

## Quick answers

**What does a recreate lose?**
Anything that was only in the database: users invited from the dashboard, apps created there but not listed in your file, dashboard sessions (you log in again) and metrics history. If you need those, keep the [SQLite volume](https://docs.ressonance.com/self-hosted/perssist-configuration) or [use MySQL](https://docs.ressonance.com/self-hosted/storing-data-on-mysql). Provisioning works with both.

**What if I forget the password variable?**
You get a new random password on every new database. Set it.

**What if the password is weak or the email is wrong?**
Ressonance refuses to start the WebSocket server and prints `Invalid provision user configuration:` along with the reason. It fails loudly so you don't end up with an instance you can't log in to. The password needs 8+ characters, mixed case and a number.

**What if an app is misconfigured?**
For example, a missing key because an environment variable isn't set, or two apps with the same `app_id`. The logs show `Invalid default apps configuration:`, no app from the file is installed, and the rest of Ressonance runs normally.

**Does `.env` inside the image override my compose values?**
No. Values from the compose file take precedence, and an empty value falls back to the default.

---

The full reference, including the field list for each app, is in the [provisioning docs](https://docs.ressonance.com/self-hosted/provision). Ressonance is open source, so if something here doesn't fit your setup, open an issue.
