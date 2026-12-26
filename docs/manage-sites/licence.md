---
title: "Pro license"
description: "Activate, check or revoke your GrabWP Tenancy Pro license key, and what happens without one."
sidebar_label: "Pro license"
tags: [license, plan-pro, for-operator, for-cs]
last_verified_version: "Pro 1.1.23"
last_verified_date: "2026-12-26"
---

**Short answer:** paste your `GRABWPPRO-` license key or your WPBay purchase code on **Tenancy > License** and click **Activate License** (since Pro 1.1.23). While Pro is active without a valid license, you cannot create or edit sites and Pro updates are not offered.

**Needs:** Pro

## How it works

The license ties your Pro copy to this WordPress install. Activating a `GRABWPPRO-` key sends this site's domain and your key to GrabWP / Polar. Activating a WPBay purchase code (since Pro 1.1.23) sends the purchase code, this site's URL and the site admin email to `releases.grabwp.com`, which passes them to WPBay. After activation, GrabWP checks the license about once a day. If the license server cannot be reached, the license stays active and GrabWP tries again later.

For a WPBay purchase code, GrabWP remembers the site URL used at activation, so the license stays valid if the site URL changes later.

You can also activate the license in the **License** step of the setup wizard when you first install Pro. See [Install GrabWP](/manage-sites/install).

## Activate

1. Open **Tenancy > License** on the main site. The page title is **GrabWP Tenancy Pro License**. WPBay purchase codes must be activated, checked and revoked from the main site, not from a client site.
2. Copy your key:
   - If you bought directly from GrabWP, open the **Customer Portal** link on the page, sign in with your purchase email and copy your `GRABWPPRO-` key.
   - If you bought on WPBay, copy your purchase code from **My Downloads** on WPBay.
3. Paste it into **License key or WPBay purchase code**.
4. Click **Activate License**. You should see `License activated.`

![GrabWP Tenancy Pro License](../images/10-license.png)

No key yet? See [Before you buy](/before-you-buy).

## Check your license

After activation the page shows:

| Field | What it shows |
|---|---|
| **Customer** | The name on the license. |
| **Email** | The email on the license. |
| **License key** | Your key, masked. The full key is never shown again. |
| **Status** | For example **Granted**. |
| **Expires** | The expiry date, or **No Expiry**. |

For a WPBay purchase code, **License key** shows the masked suffix without a `GRABWPPRO-` prefix, **Expires** shows **No Expiry**, and **Customer** and **Email** stay blank.

## Without a valid license

With Pro active but no valid license:

- Creating or editing a site stops with `Please activate your GrabWP Tenancy Pro license before managing tenants.` or `Your GrabWP Tenancy Pro license is invalid or expired. Please re-activate.`
- Pro updates are not offered. When a new version is out, wp-admin shows a warning notice. If you already activated a license that is now invalid or expired, the **Renew your license** link in that notice opens **Tenancy > License** in wp-admin (since Pro 1.1.22).

Your existing sites keep running.

## Move or revoke a license

1. On the old main site, open **Tenancy > License** and click **Revoke license**.
2. Confirm `Revoke this license? Pro features will be disabled until you re-activate.` You should see `License revoked.`
3. Activate the key on the new site.

If you use a `GRABWPPRO-` key and the old site is gone, open the **Customer Portal**, remove the old activation there, then click **Activate License** on the new site.

## Limits

- Your server must be able to reach the license service over HTTPS (`api.polar.sh` for `GRABWPPRO-` keys, `releases.grabwp.com` for WPBay purchase codes). A firewall, or a `WP_HTTP_BLOCK_EXTERNAL` line in the main site's `wp-config.php`, can stop activation. **Block External Requests** in [Free settings](/manage-sites/free-settings) only affects your sites, not the main site, so it does not block the license.
- WPBay purchase codes must be activated, checked and revoked from the main site, not from a client site.
- **Staging copies (WPBay purchase codes only):** if you make a full staging copy of a site with an active WPBay purchase code, clicking **Revoke license** on staging also revokes production (because staging keeps the saved production activation URL). Re-activating on production fixes it.
- Keep your key or purchase code private. Do not paste it in public posts or chats.

## Related

- [Pro license messages](/help/pro-license-messages)
- [Install GrabWP](/manage-sites/install)
- [Before you buy](/before-you-buy)
- [Pro settings](/manage-sites/pro-settings)
