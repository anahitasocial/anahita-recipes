# quartier

A neighbourhood of its own, a *quartier* in French. It has its people, and a
channel for each local shop, business and facility. These are the grocer,
the boutique and the café, the clinic, the library and the community
centre. Each channel posts its news, photos and videos, and hosts
its events. Neighbours follow the places they use, and find what is on near
them. There are no groups, articles or topics, and no sound alone.

It federates over ActivityPub and AT Protocol. One neighbourhood can follow
the next one's library or rink. People on the fediverse, and on Bluesky and
the rest of the Atmosphere, can follow and reply.

**Tried on every change.** On a GitHub runner, [smoke.sh](../smoke.sh) runs
`make init`, `make server`, `make tunnel` and `make apply`. It then checks
that every service is ready, and that the server offers what its
`instance.json` says. The test does not try a domain of its own, Let's
Encrypt's certificates, mail or `make web`. If you run the recipe on a
machine of your own, tell us how it went in an
[issue](https://github.com/anahitasocial/anahita-recipes/issues).

**Still to come,** when a neighbourhood asks for it: a directory of
channels by kind, as health, food, shops and parks. Opening hours
in a channel's About card are to come too. Until then, a channel's
description and hashtags say what it is.

## Contents

1. [What it chooses](#what-it-chooses)
2. [Three things to decide first](#three-things-to-decide-first)
3. [What you need](#what-you-need)
4. [From an empty machine to the first person signed in](#from-an-empty-machine-to-the-first-person-signed-in)
5. [Running it](#running-it)
6. [Upgrading](#upgrading)
7. [Backups](#backups)
8. [Files at a provider instead of Garage](#files-at-a-provider-instead-of-garage)

## What it chooses

Every choice is in [k8s/config.env](k8s/config.env), with a comment that
says why. What the server offers is in [k8s/instance.json](k8s/instance.json).
After you copy the recipe, the choices are yours to change. Run
`make apply` to apply a change.

| Setting | quartier chooses | Why |
| --- | --- | --- |
| `instance.json` | People, channels and events; notes, photos and videos | Each place is a channel. Its admins post as the channel and host its events. A channel can read its website's feed, such as the local paper's or the library's news. No menu, composer or tab offers groups, articles or topics, and the services refuse them |
| `REGISTRATION_MODE` | `invite` | Only people an administrator invites. Strangers and scripts cannot fill a new server before you write its rules. Choose `approval` when anybody may ask |
| `SITE_READ_ACCESS` | `public` | Anybody may read what is public, signed in or not |
| `FEDERATION_PROTOCOLS` | `activitypub,atproto` | Both networks. Each profile still chooses whether it federates |
| `CHANNELS_FROM`, `EVENTS_FROM` | `registered` | Anybody signed in makes a channel for their shop or clinic, and events. `administrators` keeps either to the server's administrators |
| `VIDEO_UPLOADS` | `on` | Up to ten minutes and 500 MB, which one machine of 4 GB manages |
| `AUDIO_UPLOADS` | `off` | No sound alone. `instance.json` says the same |
| `TRANSLATION_PROVIDERS` | `bergamot` | Translate under a post in another language, by Mozilla's engine on this machine, with no key and nothing sent elsewhere. About 700 MB while in use. Add `deepl` with a key for DeepL too |
| `FILE_SWEEP` | `on` | Every night, it removes stored files that nothing names any more |
| Files | Garage, on the machine | No other account needed |

It runs everything Anahita has but messages, with MySQL, Valkey, RabbitMQ
and Garage on the same machine, at the version named in
[k8s/kustomization.yml](k8s/kustomization.yml).

![One machine running k3s. Traefik takes every request and hands it to the
gateway, or to web-shell for the web app. Thirteen services always run, with
three shared over gRPC; nine others, dashed, run because a quartier
offers what they bring. Messages are not run. MySQL, Valkey, RabbitMQ and
Garage keep the data, and four jobs run by the clock or once.](images/what-runs.svg)

Anahita is many small services, and each does one thing. A server runs only
the services for what it offers. A quartier does not run message-service.
[k8s/not-run.yml](k8s/not-run.yml) gives it no replicas, so it uses no
memory. Its address stays, for the gateway. To offer messages, remove it
from that file and from `instance.json`.

<!-- what-runs:start -->

**What each service does,** of those it runs:

| Service | What it does |
| --- | --- |
| `web-shell` | Serves the web app, each page with its own title and picture, so that a shared link shows as itself. |
| `auth-service` | Signing in and signing up, and the accounts people sign in with. |
| `actor-service` | Every kind of profile it offers: people, events and channels. |
| `text-service` | Notes, and the replies to any post. |
| `feed-service` | The chronological feed, reposts, and the custom feeds people make. |
| `socialgraph-service` | Who follows, blocks, mutes and subscribes to whom. |
| `like-service` | Likes. |
| `notification-service` | Notifications in the app. |
| `search-service` | Search for people, events, channels, posts and shared feeds. |
| `hashtag-service` | Hashtags. |
| `location-service` | The locations posts are tagged with, and finding them on a map. |
| `identity-image-service` | Profile and cover photos, made afresh at each size. |
| `translation-service` | Posts translated into the reader's language by Bergamot, run on this machine; its engine and models come from Mozilla the first time. |
| `moderation-service` | Reports of people and posts, the cases administrators decide, appeals, and the moderation log. |
| `graph-grpc-service` | The graph every other service reads: profiles and posts are its nodes, and the ties between them its edges. |
| `file-grpc-service` | Files, in Garage or any S3-compatible store. |
| `mail-grpc-service` | Email, over SMTP. |
| `photo-service` | Photo posts, and the pictures in a reply. |
| `video-service`, `video-worker` | Video and GIF posts; video-worker makes each ready for every screen. |
| `activitypub-service` | Joins the server to the fediverse, for the people who choose to be found there. |
| `atproto-service` | Bluesky and the rest of the Atmosphere: following profiles there, and posting there for whoever connects their own account. |
| `syndication-service`, `syndication-worker` | A channel's website feed, connected in its settings; syndication-worker reads every feed and posts what is new on the channel. |
| `link-preview-service` | The card under a note that links to a page: its title and picture. |
| `recommendation-service` | Recommendations of who to follow. |
| `import-export-service`, `import-export-worker` | A copy of one's own data to download, and a social graph brought in from elsewhere; import-export-worker does each. |
| `curation-service` | Collections and timelines: posts gathered and put in order by the people who make them, drafts until they are published. |

<!-- what-runs:end -->

## Three things to decide first

Decide these before the first person joins:

- **Who may join.** quartier chooses `invite`: only people an
  administrator invites. With `approval`, anybody may ask, and an
  administrator says yes. With `open`, anybody may join; with `closed`,
  nobody may. Before you choose `open`, read Anahita Services'
  [Registration](https://github.com/anahitasocial/anahita-services/blob/main/docs/registration.md#when-many-come-at-once).
- **Who may read.** quartier chooses `public`. Choose `registered` for a
  server that only its members can read, as a university department or a
  company may need.
- **Your terms.** The web app includes a Terms of Service and a Privacy
  Policy for you to adapt. They are not legal advice. Fill in the minimum
  age your law asks for. Make a folder,
  `web/legal/`, and put your own `tos.md` and `privacy.md` in it. Add a copy
  of anahita-web's `src/statics/legal/index.js` there, with their versions.
  Then run `make web`.

## What you need

1. **A domain,** and access to its DNS records.
2. **A mail provider** that sends over SMTP: its server, port, user name
   and password. Without mail, Anahita cannot send anybody the code to sign
   in.
3. **A machine:** Ubuntu 24.04 with 2 CPUs, 4 GB of memory and 40 GB of
   disk. [deploy/README.md](deploy/README.md) makes one at AWS, Hetzner or
   OVHcloud.
4. **On your own computer:** `git`, `make`, `ssh` with a key, `kubectl`,
   `openssl` and `perl`. Node and `yarn` build the web app. The AWS CLI
   uploads it: it speaks to Garage too, and needs no AWS account.

## From an empty machine to the first person signed in

Copy this folder, `quartier/`, to a place of your own. The folder is the
whole server. You can keep it in a private git repository: the
`.gitignore` keeps `k8s/secrets.env` out of it.

1. **Make the machine,** as [deploy/README.md](deploy/README.md) says. Note
   its address and the user that SSH signs in as.
2. **Add five DNS records** that point to the machine: your domain, and its
   `www.`, `api.`, `auth.` and `files.` names
   ([deploy/README.md](deploy/README.md#the-five-names)).
3. **Run `make init`.** It asks for the domain, the server's name, your
   email, the mail provider and the machine. It puts the domain in every
   file, and makes every password and key in `k8s/secrets.env`.
4. **Keep a copy of `k8s/secrets.env`** away from the machine and this
   computer. Without its `CRYPT_LOCAL_KEY`, nobody can sign in.
5. **Run `make server`.** Over SSH, it installs a swap file, k3s and
   cert-manager, which gets the certificates. It copies the machine's
   kubeconfig to `~/.kube/<domain>.yaml`.
6. **Run `make tunnel` in a terminal of its own.** Leave that terminal
   open. Your computer reaches Kubernetes through SSH, never over the
   internet.
7. **Run `make apply`.** The first time takes some minutes, while the
   machine fetches the images. Run `make status` to see the pods. Expect
   `web-shell` to fail until the next step gives it a web app. Every other
   pod shows `Running`, and `migration-job` and `garage-init` show
   `Completed`.
8. **Run `make web`.** It builds the web app with your server's name and
   publishes it. Your server is now at `https://<domain>`.
9. **Sign in.** You are the first super administrator, at your email.
   Anahita sends you a link to set a password. If the mail does not arrive,
   find the link in auth-service's log: `make logs SERVICE=auth-service`.
10. **Try it.** Make a post. Then invite somebody from Invites, in the
    menu. They get a link to join.

## Running it

| Task | What it does |
| --- | --- |
| `make` | Lists every task |
| `make tunnel` | Opens an SSH tunnel to the cluster. The tasks below need it |
| `make status` | Shows the pods, and how much of the machine is in use |
| `make logs SERVICE=auth-service` | Shows the last hour of a service's log |
| `make restart SERVICE=web-shell` | Restarts a service |
| `make apply` | Applies a change to `k8s/` |
| `make web` | Builds the web app again and publishes it. `REF=` names another version of anahita-web |
| `make backup` | Copies the database to the server's files now |
| `make mail-off` | Stops all email at once. `make mail-on` starts it again |

Put your own logo in `web/brand/`: `logo-512.png`, and the other files that
`web/build.sh` names. Put a theme in `web/theme/`, as anahita-web's [Your
own theme, step by
step](https://github.com/anahitasocial/anahita-web/blob/main/docs/customising.md#your-own-theme-step-by-step)
describes. Then run `make web`.

## Upgrading

1. **Run `make upgrade v1.2.4`.** It changes the version on every line of
   `k8s/kustomization.yml`, and names the release's notes.
2. **Read the release's notes.** If they list steps to do by hand, do them
   before the next step.
3. **Run `make backup`.** It copies the database, and waits until the copy
   is done.
4. **Run `make apply`.** The new version upgrades the database when it
   starts.

## Backups

1. **The database:** a job copies it every night at 03:30 UTC to the
   server's files, under `backups/mysql/`. Run `make backup` to copy it
   now. anahita-services' `docs/deploying.md` says how to restore a copy,
   under "Database, Valkey and RabbitMQ".
2. **The whole machine:** AWS takes a snapshot of the disk every day, and
   keeps each one for seven days (`deploy/aws/`). At Hetzner and OVHcloud,
   the database's copies stay on the same disk as the database until you
   enable their backups. Enable them.
3. **`k8s/secrets.env`:** keep a copy away from the machine and this
   computer.

## Files at a provider instead of Garage

An S3-compatible store at a provider can keep the files in place of Garage:
AWS S3, OVHcloud's or Cloudflare's R2. Make this change on a new server,
before anybody posts.

1. In `k8s/kustomization.yml`, remove the `garage` component.
2. In `k8s/ingress.yml`, remove the `garage` Ingress.
3. Remove the `files.` name from your DNS.
4. In `k8s/config.env`, set the store's `STORAGE_ENDPOINT`,
   `STORAGE_REGION` and `STORAGE_BUCKET`. For AWS S3, leave
   `STORAGE_ENDPOINT` empty.
5. In `k8s/config.env`, remove `STORAGE_PUBLIC_ENDPOINT` and
   `STORAGE_PATH_STYLE`, unless the store needs them.
6. In `k8s/secrets.env`, put the store's key in `STORAGE_ACCESS_KEY` and
   `STORAGE_SECRET_KEY`.
7. In `k8s/web-shell.yml` and `web/publish.sh`, replace Garage's address
   with the store's.

anahita-services' `docs/configuration.md` describes each setting, under
"Storage".
