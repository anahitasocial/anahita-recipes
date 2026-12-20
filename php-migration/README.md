# php-migration

This recipe moves a site from Anahita PHP to today's Anahita, as we moved
banu.io in October 2026. Then it removes what the years left in it that
nobody needs.

The recipe holds only the move. The new server is a
[`classique`](../classique) server. Make it first: follow its README as far
as `make apply`. This recipe then moves the old site into it.

**Not tried yet as a recipe.** We used similar scripts to move the old
anahita.io to banu.io. If anything goes wrong, open an
[issue](https://github.com/anahitasocial/anahita-recipes/issues).

## Contents

1. [How it keeps you safe](#how-it-keeps-you-safe)
2. [What you need](#what-you-need)
3. [The move](#the-move)
4. [Thinning the server](#thinning-the-server)
5. [Retiring the old site](#retiring-the-old-site)

## How it keeps you safe

1. **It only reads the old site.** It copies from the old site's dump and
   files, and changes neither. Until you retire the old site, it is the
   copy to go back to.
2. **Every task counts first.** `make database` says what it would replace,
   and `make inactive` says who it would remove. Neither changes anything.
   The same task with `-apply` makes the change.
3. **It keeps a full copy of what it removes,** in `kept/`, which only you
   can read. Look at the result before you delete those copies.
4. **You can do the move again.** Each time, `make database-apply` replaces
   the whole of the new server's database with the old one. To undo a move
   that went wrong, or thinning you regret, do the move again from the
   dump.

## What you need

1. **A `classique` server,** made as its README says, as far as
   `make apply`. Its tunnel must be open: run `make tunnel` in its folder.
2. **The old site's database, as a dump.** On the old machine, run
   `mysqldump --single-transaction <database> | gzip > old-site.sql.gz`.
3. **The old site's files:** copy here the folder that holds its `assets/`.
   Copy it from the old machine with `rsync`, or from its bucket with
   `aws s3 sync s3://<bucket>/assets ./old-files/assets`.
4. **On your computer,** in addition to what `classique` needs: Python 3,
   and Go, which runs anahita-services' tool for the files.

If the new server's folder is not `../classique`, give its folder on each
task with `SITE=<folder>`.

## The move

1. **Run `make archive DUMP=old-site.sql.gz FILES=old-files`.** It
   describes the dump, with its size and checksum, and the files: how many,
   and how large. It also proves that the dump opens. It loads the dump
   into a database of its own on the new server's MySQL, counts the people
   and the posts, and drops that database. Keep the dump and the files
   where nobody can change them.
2. **Replace the database.** This step replaces the first super
   administrator that `make init` made: from then on, you sign in as the
   old site's administrators, with their passwords. Run
   `make database DUMP=old-site.sql.gz` to see what it would replace. Then
   run `make database-apply DUMP=old-site.sql.gz`. It asks you to type the
   domain, and the server's `make backup` copies the database as it is. It
   then puts the old database in place of the new one, and runs the
   migration job, which finds the PHP tables and upgrades them. Last, it
   starts every service again.
3. **Move the files.** Run `make files FILES=old-files` to see what it
   would do. Then run `make files-apply FILES=old-files`. It uploads the
   old files to the new server's files, then moves them to where today's
   Anahita looks for them. It uses anahita-services'
   `scripts/s3-migration -from v0`, at the version the server runs.
4. **Run `make check`.** It counts what there is, by kind. It checks that
   no post lacks its owner or its parent, and that no link lacks either
   end. It also checks that every photo file named is stored. Then look at
   the server.
5. **Tidy the old files.** Wait until the server shows its pictures. Run
   `make files-tidy` to see what it would remove. Then run
   `make files-tidy-apply`. It removes the files in the old layout, each
   one only when its copy is in place.

## Thinning the server

A server that has run for years holds what nobody needs any more. These
tasks are general versions of what we did for banu.io. Each one counts
first, and keeps a copy of what it removes. Each removes through the API,
as the web app does, so counts, hashtags and threads stay right. The tasks
sign in as an administrator, and ask for the password. They use the only
super administrator, or the one you name with `AS=<handle>`.

| Task | What it removes |
| --- | --- |
| `make inactive BEFORE=2020-01-01 KEEP=picard,sisko` | People who have not visited since that day and wrote nothing, with what they own. Administrators and the people named in `KEEP` stay |
| `make old-posts BEFORE=2017-01-01` | Notes, articles and topics written before that day, with their threads. `WHO=<handle>` removes only one person's. Photos stay |
| `make no-author` | Posts whose author is gone, shown to nobody |
| `make move-photos FROM=<group> TO=<person>` | Nothing. It moves the photos that `TO` posted in a group or on a profile to their own profile, with their files. `ALL=1` moves every photo there |
| `make groups GROUPS=<group>,<group>` | Groups, with everything in them. `EMPTY=1` removes every group with no posts. First, move what you want to keep |
| `make sweep-apply` | Hashtags and locations that no post carries any more. It removes them now, not at night |

Add `-apply` to a task to make the change:
`make inactive-apply BEFORE=2020-01-01`. The server itself removes stored
files that nothing names any more, every night (`FILE_SWEEP=on`).

## Retiring the old site

Do these steps after you look at the new server, and after you tell people
about the move:

1. Make the old site read-only, or stop it. If the old site and the new
   server share a domain, point the domain at the new server.
2. Keep the dump and the files where nobody can delete them by mistake.
   Keep them for as long as you may need to go back.
3. Then remove the old machine and its database at your provider.

These are your provider's steps, not this recipe's.
