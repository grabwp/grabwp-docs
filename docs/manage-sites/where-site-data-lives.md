---
title: "Where site data lives"
description: "The folders GrabWP uses for your sites' files, settings and databases, and how to move an older folder."
sidebar_label: "Where site data lives"
tags: [server, database, plan-base, plan-pro, for-operator]
last_verified_version: "Base 1.1.15, Pro 1.1.18"
last_verified_date: "2026-11-08"
---

**Short answer:** GrabWP keeps everything about your sites in one data folder, by default `wp-content/grabwp-tenancy`. Each site has a subfolder named after its ID. Pro adds a config folder and, for SQLite sites, a database folder. **Tenancy > Status** warns if a folder is missing or in a risky place.

**Needs:** Free. Pro adds the config and SQLite folders.

## The data folder

Default: `wp-content/grabwp-tenancy`. Inside it:

| Path | What it holds |
|---|---|
| `tenants.php` | The list of sites, their domains and the routing mode. |
| `settings.php` | The [Free settings](/manage-sites/free-settings). |
| `management.php` | Optional site names and tags, plus the **Enable names and tags** setting. Removed for a site when that site is deleted. See [Create and manage sites](/manage-sites/create-and-manage-sites#manage-tags). |
| `{tenant_id}/uploads` | One site's images and files (when it has its own uploads folder). |
| `{tenant_id}/plugins` and `{tenant_id}/themes` | One site's own plugins and themes (Pro, when the site has its own). |
| `suspended/{tenant_id}.php` | Present while a site is blocked (Pro + WaaS). |

Sites that share uploads with the main site use the main `wp-content/uploads` folder instead. With [S3 storage](/manage-sites/s3-storage), uploads are in your bucket.

## Pro folders

| Folder | Default | What it holds |
|---|---|---|
| Pro config | `wp-content/grabwp-tenancy-pro` | `config.php` with the [Pro settings](/manage-sites/pro-settings), and one `{tenant_id}/config.php` per site with that site's Pro settings. |
| SQLite databases | `wp-content/grabwp-tenancy-sqlite` | One `{tenant_id}` folder per isolated SQLite site with its database file. Removed when you delete the site (folders left on disk by earlier Pro versions can be removed by hand). |
| Domain symlinks | `wp-content/grabwp-tenancy-domains` | Only used when **Enable Domain Symlink** is on. |

You can move these folders on **Tenancy > Pro Settings > Directories** (or **Domains Directory** on the **Symlink** tab), or with constants in `wp-config.php`. Moving **Pro Config Dir** moves the per-site config files only. The main `config.php` always stays in `wp-content/grabwp-tenancy-pro`.

Sites on a MySQL database (shared or their own) keep their data in MySQL, not in these folders. See [Database options](/manage-sites/database-options).

## Check on the Status page

Open **Tenancy > Status**.

![Status page](../images/09-status-base.png)

| Warning | What to do |
|---|---|
| `Data directory is missing.` | Create the folder or check its permissions, then reload the page. |
| `Data directory inside uploads/` | The data folder is inside `wp-content/uploads`, where files are easier to expose or delete by mistake. Move it (see below). |
| `Pro config directory inside uploads/` | Same, for the Pro config folder. |
| `SQLite directory inside uploads/` | Same, for the SQLite folder. |

If the folders are not writable, you cannot create sites or save settings. See [MU-plugin or data directory notice](/help/mu-plugin-or-data-directory-notice).

## Move an older folder

Older installs used `wp-content/grabwp` or `wp-content/uploads/grabwp-tenancy`. GrabWP still reads them, and the **Status** page shows `You're using a legacy path structure. To comply with WordPress standards:` with three steps:

1. Deactivate the plugin.
2. Rename and move the whole old folder to `wp-content/grabwp-tenancy`. The notice shows both paths.
3. Reactivate the plugin.

Do not move the folder while the plugin is active, and take a full backup of the files first.

**Check:** reload **Tenancy > Status**. The legacy notice is gone, and your sites open as before.

## Limits

- Back up the whole data folder (and the Pro folders) together with your database. A site is not complete without its files.
- Do not edit `tenants.php` or the config files by hand. Use wp-admin or [WP-CLI](/manage-sites/wp-cli).

{/*
Draft for the unreleased D93 change. Do not publish until the change ships and
the released version and instructions have been checked again. When unhiding,
set the real "since" release version and last_verified_date, and update
static/llms.txt.

## Move your site to another server

Take a complete backup before moving. Keep the old server and its files until
you have checked the new site. Ask your host for help if you are not comfortable
working with server files or databases.

1. Copy the WordPress files, including the entire wp-content folder, and the
   main WordPress database. Include the GrabWP data, Pro config and SQLite
   folders, including hidden files. Copy any custom folder outside wp-content as
   well. Copy each separate MySQL database used by a site.
2. Preserve the old server's Pro config.php, including any copy under
   wp-content/grabwp-tenancy-pro or the older wp-content/uploads/grabwp-tenancy-pro
   location. It may hold the GrabWP salt, a key used to unlock saved secrets.
   Keep the files private and do not generate a new salt or share its value.
   Before replacing any new-server config, keep a private backup of it too. If
   both locations contain a config, ask your host or support to identify the
   correct old file and active location before restoring it.
3. Check wp-config.php on the new server. Preserve the old
   GRABWP_TENANCY_SALT line if it was set, and preserve the
   GRABWP_TENANCY_SQLITE_FILE_HASHED setting if used. Do not copy database
   connection settings blindly: the new host may need different values. Check
   any GRABWP_TENANCY_BASE_DIR, GRABWP_TENANCY_PRO_BASE_DIR,
   GRABWP_TENANCY_SQLITE_DIR and GRABWP_WORDPRESS_CONTENT_DIR settings for paths
   that need to change on the new server.
4. Check custom folder paths under Tenancy > Pro Settings > Directories and
   update paths that point to the old server. If a configured folder is missing,
   GrabWP warns and falls back to a default folder. A SQLite site may stop if
   its database cannot be located safely. If domain symlinks are enabled, use
   Sync All Tenant Domain Symlinks under Pro Settings > Symlink. Use Fix All
   Tenant Broken Symlinks there if plugin or theme links are broken.
5. Ask your host to reset PHP's opcode cache if copied PHP files still appear
   to use old settings. Check the main site and each customer site, including
   database connections and saved storage settings, before retiring the old
   server. If an isolated MySQL host or credentials changed, check each site's
   connection settings with your host. An existing site's blank password field
   keeps its saved password. Recreate each site's MySQL user with the same
   password, or enter a new one. New sites reuse the default MySQL password
   only when their host exactly matches the saved default host. Check every
   SQLite site before pointing DNS to the new server or letting visitors in.

Your license stays active after the move. Do not re-enter the key. Contact
support if it shows as inactive.

If a notice reports a salt mismatch or says saved passwords may not work, do
not dismiss it as resolved. Back up wp-config.php and both servers' Pro config
files privately. Ask your host or support to identify and restore the correct
old config and old GRABWP_TENANCY_SALT setting. Remove a new-server salt line
only if the old server had no such setting. If the notice says GrabWP is using
the saved key, you can follow it. Do not post either key.

You may see these notices:

- "Your saved GrabWP passwords were locked with a key from another server. Copy wp-content/grabwp-tenancy-pro/config.php from the old server into the same place here, then reload this page."
- "An older config.php exists in wp-content/uploads/grabwp-tenancy-pro and was not used."

If GrabWP says its encryption key cannot be saved, first identify and safely
restore the correct old config, keeping a private backup of any new-server
config before replacing it. The default config takes priority over the older
uploads copy, so retain both and ask for help if the active file is unclear.
Only after the correct config is restored should your host check permissions
on its active folder and file, then reload the admin page. If the warning
remains, ask your host or support for help before continuing.

If a SQLite site shows "Site temporarily unavailable" and asks the owner to
check its database files, check the configured SQLite folder and the affected
site's folder. GrabWP can use the only database file when the expected filename
is missing. If several candidates exist, it stops the site instead of choosing
one. Keep a backup of every file, including SQLite sidecars, and ask your host
or support to identify the correct database before moving any files. A 503 can
also have other causes; see /help/site-shows-temporarily-unavailable.

If a WordPress installer appears for an existing SQLite site, stop. Do not run
the installer. If the URL was already loaded, an empty database file may have
been created under the expected name. Ask your host or support to move that
empty file aside and keep it, then identify and restore the correct SQLite
database and its sidecar files from the backup to the configured location.
*/}

## Related

- [Install GrabWP](/manage-sites/install)
- [Backup and restore](/manage-sites/backup-and-restore)
- [Pro settings](/manage-sites/pro-settings)
- [MU-plugin or data directory notice](/help/mu-plugin-or-data-directory-notice)
