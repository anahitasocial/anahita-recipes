# vidéothèque

Video sharing, each person's own: arts, music, news and lectures. Videos
of up to an hour, sound for music and talks, alone or as albums of up to
twenty, and the replies under them.
Each person's profile is where their videos are. No posts of words alone
(notes, articles or topics), no photo posts, and no groups, events or
channels. With federation on ActivityPub and AT Protocol, so that people
on the fediverse, on Bluesky and the rest of the Atmosphere can follow,
watch and reply.

**Tried on every change,** up to a running server: [smoke.sh](../smoke.sh)
runs `make init`, `make server`, `make tunnel` and `make apply` on a GitHub
runner as its machine, then checks that every service it runs is ready and
that it offers what its `instance.json` says. Not tried there: a domain of
its own, Let's Encrypt's certificates, mail, and `make web`. If you run it
on a machine of your own, tell us how it went in an
[issue](https://github.com/anahitasocial/anahita-recipes/issues).

**Still to come,** each a piece of work of its own: a grid of
thumbnails as its home, where it is now the chronological feed
(anahita-services' roadmap row 139); adaptive streaming (HLS), so that a
long video starts at once on a slow connection; captions; and playlists.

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

Every choice is in [k8s/config.env](k8s/config.env), with a line saying
why, and what the server offers is in [k8s/instance.json](k8s/instance.json).
Once copied, they are yours to change; `make apply` puts a change in
place.

| Setting | vidéothèque chooses | Why |
| --- | --- | --- |
| `instance.json` | People; videos and sound, and replies | What a vidéothèque is for: each person's videos on their own profile, not groups. Groups, events, channels, articles, topics and photo posts are in no menu, composer or tab, and the services refuse them |
| `REGISTRATION_MODE` | `invite` | Only those an administrator invites, so that a new server is not filled by strangers, or by scripts, before its rules are written; `approval` when you are ready for anybody to ask |
| `SITE_READ_ACCESS` | `public` | What is public may be read by anybody, signed in or not |
| `FEDERATION_PROTOCOLS` | `activitypub,atproto` | Both networks. Each profile still chooses whether it federates |
| `VIDEO_UPLOADS`, `AUDIO_UPLOADS` | `on`; videos up to an hour and 4 GB | Long enough for a lecture or a concert, on the larger machine below |
| `FILE_SWEEP` | `on` | Stored files that nothing names any more are removed every night |
| Files | A provider's S3 store, or Garage to begin | Videos fill a disk: see [Files at a provider](#files-at-a-provider-instead-of-garage) |

It runs what it offers, with MySQL, Valkey, RabbitMQ and Garage on the same
machine, at the version named in [k8s/kustomization.yml](k8s/kustomization.yml).

![One machine running k3s. Traefik takes every request and hands it to the
gateway, or to web-shell for the web app. Twelve services always run, with
three shared over gRPC; seven others, dashed, run because a vidéothèque offers
what they bring. Photo posts and channels' website feeds are not run. MySQL,
Valkey, RabbitMQ and Garage keep the data, and four jobs run by the clock
or once.](images/what-runs.svg)

Anahita is small services, each doing one thing, so a server runs only what
it offers. A vidéothèque does not run photo-service, syndication-service or
syndication-worker: [k8s/not-run.yml](k8s/not-run.yml) gives them no
replicas, so they use no memory, and their addresses stay for the gateway.
To offer one again, take it out of that file, add its kinds to
`instance.json`, and turn its setting on.

<!-- what-runs:start -->

**What each service does,** of those it runs:

| Service | What it does |
| --- | --- |
| `web-shell` | Serves the web app, each page with its own title and picture, so that a shared link shows as itself. |
| `auth-service` | Signing in and signing up, and the accounts people sign in with. |
| `actor-service` | Every kind of profile it offers: people. |
| `text-service` | The replies under any post. A vidéothèque takes no notes, articles or topics: it runs for the replies. |
| `feed-service` | The chronological feed, reposts, and the custom feeds people make. |
| `socialgraph-service` | Who follows, blocks, mutes and subscribes to whom. |
| `like-service` | Likes. |
| `notification-service` | Notifications in the app. |
| `search-service` | Search for people, posts and shared feeds. |
| `hashtag-service` | Hashtags. |
| `location-service` | The locations posts are tagged with, and finding them on a map. |
| `identity-image-service` | Profile and cover photos, made afresh at each size. |
| `abuse-report-service` | Reports of people and posts, and the cases administrators decide. |
| `graph-grpc-service` | The graph every other service reads: profiles and posts are its nodes, and the ties between them its edges. |
| `file-grpc-service` | Files, in Garage or any S3-compatible store. |
| `mail-grpc-service` | Email, over SMTP. |
| `video-service`, `video-worker` | Video, GIF and audio posts; video-worker makes each ready for every screen. |
| `activitypub-service` | Joins the server to the fediverse, for the people who choose to be found there. |
| `atproto-service` | Bluesky and the rest of the Atmosphere: following profiles there, and posting there for whoever connects their own account. |
| `link-preview-service` | The card under a note that links to a page: its title and picture. |
| `recommendation-service` | Recommendations of who to follow. |
| `import-export-service`, `import-export-worker` | A copy of one's own data to download, and a social graph brought in from elsewhere; import-export-worker does each. |
| `curation-service` | Collections and timelines: posts gathered and put in order by the people who make them, drafts until they are published. |

<!-- what-runs:end -->

## Three things to decide first

Before the first person joins:

- **Who may join.** `invite`, as chosen, only those an administrator
  invites; `approval`, anybody may ask and an administrator says yes;
  `open`, anybody; `closed`, nobody. Before `open`, read Anahita Services'
  [Registration](https://github.com/anahitasocial/anahita-services/blob/main/docs/registration.md#when-many-come-at-once).
- **Who may read.** `public`, as chosen; `registered` for a server for its
  members only, as a school or a company may need.
- **Your terms.** The web app comes with a Terms of Service and a Privacy
  Policy to begin from, which are not legal advice. Put your own in
  `web/legal/` (`tos.md`, `privacy.md`, and anahita-web's
  `src/statics/legal/index.js` with their versions) and `make web`.

## What you need

1. **A domain,** and access to its DNS records.
2. **A mail provider** that sends over SMTP: its server, port, user name
   and password. Without mail, nobody can be sent the code to sign in.
3. **A machine:** Ubuntu 24.04 with 4 CPUs, 8 GB of memory and 80 GB of
   disk: making each size of a video takes both. Change the size in
   `deploy/` before `make server`. [deploy/README.md](deploy/README.md) makes one at AWS, Hetzner or
   OVHcloud.
4. **On your own computer:** `git`, `make`, `ssh` with a key, `kubectl`,
   `openssl` and `perl`; Node and `yarn` to build the web app; and the AWS
   CLI to upload it (it speaks to Garage too, and needs no AWS account).

## From an empty machine to the first person signed in

Copy this folder, `videotheque/`, somewhere of your own: it is the whole server.
Keep it in a private git repository if you like; `k8s/secrets.env` is never
committed.

1. **Make the machine** ([deploy/README.md](deploy/README.md)), and note its
   address and the user to sign in as.
2. **Point the five names at it:** your domain, and its `www.`, `api.`,
   `auth.` and `files.` ([deploy/README.md](deploy/README.md#the-five-names)).
3. **`make init`.** It asks for the domain, the server's name, your email,
   the mail provider and the machine, puts the domain in every file, and
   makes every password and key into `k8s/secrets.env`. **Keep a copy of
   that file somewhere safe:** without its `CRYPT_LOCAL_KEY` nobody can sign
   in.
4. **`make server`.** Over SSH: a swap file, k3s, and cert-manager, which
   gets the certificates. It brings the machine's kubeconfig to
   `~/.kube/<domain>.yaml`.
5. **`make tunnel`,** in a terminal of its own, left open. Kubernetes is
   reached through SSH, never over the internet.
6. **`make apply`.** The first time takes some minutes, while the images
   are fetched. `make status` shows the pods: every one `Running`, and
   `migration-job` and `garage-init` `Completed`, but for `web-shell`,
   which waits, failing to start, until there is a web app to send: the
   next step.
7. **`make web`.** Builds the web app with your server's name and puts it
   live. Your server is now at `https://<domain>`.
8. **Sign in.** The first super administrator, your email, is sent a link
   to set a password. If the mail has not arrived, the link is in
   auth-service's log: `make logs SERVICE=auth-service`.
9. **Try it:** make a post, and invite somebody: Invites, in the menu, sends
   them a link to join.

## Running it

| Task | What it does |
| --- | --- |
| `make` | Lists every task |
| `make tunnel` | Opens the way to the cluster; the tasks below need it |
| `make status` | The pods, and how much of the machine is in use |
| `make logs SERVICE=auth-service` | The last hour of a service's log |
| `make restart SERVICE=web-shell` | Starts a service again |
| `make apply` | Puts a change to `k8s/` in place |
| `make web` | Builds the web app again and puts it live; `REF=` for another version of anahita-web |
| `make backup` | Copies the database into the files now |
| `make mail-off` | Stops every email at once; `make mail-on` sends again |

A logo of your own goes in `web/brand/` (`logo-512.png`, and the others
`web/build.sh` names), a theme in `web/theme/`
([Your own theme, step by step](https://github.com/anahitasocial/anahita-web/blob/main/docs/customising.md#your-own-theme-step-by-step), in anahita-web's docs); then
`make web`.

## Upgrading

```sh
make upgrade v1.2.4
make backup
make apply
```

`make upgrade` changes the version on every line of
`k8s/kustomization.yml`, and names the release's notes: read what it needs
before `make apply`. `make backup` copies the database first, and waits
until the copy is done. The database is upgraded as the new version starts.

## Backups

1. **The database** is copied every night at 03:30 UTC into the server's
   files, under `backups/mysql/`; `make backup` does it at once.
   anahita-services' `docs/deploying.md`, under "Database, Valkey and
   RabbitMQ", says how to restore one.
2. **The whole machine:** AWS keeps a snapshot of the disk every day, for
   seven days (`deploy/aws/`). At Hetzner and OVHcloud, turn on their
   backups; the database's copies are on the same disk as the database
   until you do.
3. **`k8s/secrets.env`:** a copy somewhere other than the machine and this
   computer.

## Files at a provider instead of Garage

A provider's S3-compatible store (AWS S3, OVHcloud's, Cloudflare's R2) can
keep the files in place of Garage, on a new server, before anybody posts:

1. In `k8s/kustomization.yml`, remove the `garage` component.
2. In `k8s/ingress.yml`, remove the `garage` Ingress, and the `files.`
   name from your DNS.
3. In `k8s/config.env`, give the store's `STORAGE_ENDPOINT` (empty for AWS
   S3), `STORAGE_REGION` and `STORAGE_BUCKET`, and remove
   `STORAGE_PUBLIC_ENDPOINT` and `STORAGE_PATH_STYLE` unless the store asks
   for them; in `k8s/secrets.env`, its key in `STORAGE_ACCESS_KEY` and
   `STORAGE_SECRET_KEY`.
4. In `k8s/web-shell.yml` and `web/publish.sh`, the store's address in place
   of Garage's.
5. Let the web app's address `PUT` to the bucket (CORS), where videos and
   sounds are sent.

anahita-services' `docs/configuration.md`, under "Storage", describes each
setting.
