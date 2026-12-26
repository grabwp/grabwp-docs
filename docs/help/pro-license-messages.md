---
title: "Pro license messages"
description: "What each error message on Tenancy > License means and how to activate, check or revoke your GrabWP Tenancy Pro license key or WPBay purchase code."
sidebar_label: "Pro license messages"
tags: [troubleshooting, license, plan-pro, for-operator, for-cs]
last_verified_version: "Pro 1.1.23"
last_verified_date: "2026-12-26"
---

**Short answer:** GrabWP Tenancy Pro accepts either a `GRABWPPRO-` license key (bought from GrabWP) or a WPBay purchase code (since Pro 1.1.23) under **Tenancy > License**. If activation, checking or revoking fails, check the key format, make sure you are on the main site and your server can reach the license service over HTTPS, or check your existing activations.
**Needs:** Pro

## Symptom

On **Tenancy > License** (or the **License** step of the setup wizard), clicking **Activate License** or **Revoke license** shows one of these messages:

![GrabWP Pro License](../images/10-license.png)

- `Please enter a license key.`
- `This does not look like a valid license key. Enter a GRABWPPRO- key or a WPBay purchase code.`
- `WPBay licenses must be activated from the main site.` / `WPBay licenses must be validated from the main site.` / `WPBay licenses must be deactivated from the main site.` / `WPBay license operations must be run from the main site.`
- `Invalid WPBay purchase code. Please check the code and try again.`
- `This WPBay purchase code is not valid for GrabWP Tenancy Pro.`
- `This WPBay order is not available (it may have been refunded or cancelled).`
- `Your WPBay subscription is inactive. Please renew it before activating.`
- `This purchase code is already active on another site. Please revoke it on the other site first.`
- `License server is temporarily unavailable. Please try again.`
- `A valid admin_email is required for activation.`
- `Organization ID not configured.`
- `Invalid response from license server.`
- `Activation failed (HTTP %d).`
- `Validation failed (HTTP %d).`
- `Deactivation failed (HTTP %d).`
- `Activation mismatch; refusing to clear license.`

## Cause

| If you see | It means |
|---|---|
| `Please enter a license key.` | The **License key or WPBay purchase code** field was empty when **Activate License** was clicked. |
| `This does not look like a valid license key. Enter a GRABWPPRO- key or a WPBay purchase code.` | The entered text is neither a `GRABWPPRO-` key (letters, digits and hyphens after `GRABWPPRO-`) nor a WPBay purchase code (12 to 100 alphanumeric characters separated by at least one hyphen, not starting with `GRABWPPRO-`). |
| `WPBay licenses must be activated from the main site.` / `WPBay licenses must be validated from the main site.` / `WPBay licenses must be deactivated from the main site.` / `WPBay license operations must be run from the main site.` | A WPBay license action was attempted on a client site instead of the main site. |
| `Invalid WPBay purchase code. Please check the code and try again.` | WPBay did not recognize the purchase code. |
| `This WPBay purchase code is not valid for GrabWP Tenancy Pro.` | The WPBay purchase code belongs to a different product. |
| `This WPBay order is not available (it may have been refunded or cancelled).` | The WPBay order is no longer active (for example refunded or cancelled). |
| `Your WPBay subscription is inactive. Please renew it before activating.` | The WPBay subscription tied to the purchase code is not active. |
| `This purchase code is already active on another site. Please revoke it on the other site first.` | The WPBay purchase code is already activated on another WordPress site. |
| `License server is temporarily unavailable. Please try again.` | `releases.grabwp.com` or WPBay could not be reached or returned a temporary error. During daily checks, your license stays active and GrabWP retries later. |
| `A valid admin_email is required for activation.` | The main site's **Settings > General > Administration Email Address** is empty or invalid when activating a WPBay purchase code. |
| `License service is not configured.` | The `releases.grabwp.com` WPBay license service is missing its server configuration. Wait a moment and try again, or contact support. |
| `Organization ID not configured.` | The constant `GRABWP_TENANCY_PRO_POLAR_ORG_ID` is missing or empty in the plugin files. |
| `Invalid response from license server.` | The activation or validation request returned HTTP 200, but the response body did not contain the expected JSON data (for example, if a firewall or proxy altered the reply). |
| `Activation failed (HTTP %d).` | The license server rejected the activation request (for example, the key is already activated on another domain, expired, disabled, or revoked). |
| `Validation failed (HTTP %d).` | The license server returned an unexpected HTTP status when checking license details. |
| `Deactivation failed (HTTP %d).` | The license server rejected or could not complete revocation. Your local license stays saved until revocation succeeds. |
| `Activation mismatch; refusing to clear license.` | While revoking a `GRABWPPRO-` license, the activation ID reported by the browser did not match the `activation_id` stored on record for this site. |

## Check

1. Confirm you are in the main site admin (**Tenancy > License**), not a client site.
2. If the site is not yet licensed, check that your `GRABWPPRO-` key or WPBay purchase code has no extra spaces before or after it. For WPBay activation, also check that **Settings > General > Administration Email Address** on the main site is a valid email.
3. If the site is already licensed, check the **Status** row on the **GrabWP Tenancy Pro License** table. Local status is stored as `active`, `inactive`, or `invalid`. For `GRABWPPRO-` keys, Polar can report `granted`, `revoked`, `disabled`, or `expired`. For WPBay purchase codes, `releases.grabwp.com` reports `granted`, `revoked`, or `expired`.
4. Check that your server firewall or a `WP_HTTP_BLOCK_EXTERNAL` line in the main site's `wp-config.php` does not block outbound HTTPS to `api.polar.sh` (for `GRABWPPRO-` keys) or `releases.grabwp.com` (for WPBay purchase codes). **Block External Requests** under **Tenancy > Settings > Performance & Security** only applies to client sites, not the main site.

## Fix

1. If you bought directly from GrabWP, copy your full `GRABWPPRO-` key from the **Customer Portal** link shown on **Tenancy > License** (sign in with your purchase email). If you bought on WPBay, copy your purchase code from **My Downloads** on WPBay.
2. Paste it into **License key or WPBay purchase code** on the main site and click **Activate License**.
3. If the key or code is already active on another site:
   - For a `GRABWPPRO-` key, open the **Customer Portal** link on **Tenancy > License**, deactivate the old domain activation there, and click **Activate License** again in wp-admin.
   - For a WPBay purchase code, click **Revoke license** on the other site's main wp-admin first, then activate on the new site. (If revoking on a full staging copy revoked production, re-activate on production.)
4. If you see `Organization ID not configured.`, reinstall a clean copy of **GrabWP Tenancy Pro** so the default plugin constants are restored.
5. Never paste your license key or WPBay purchase code into a public community chat or forum post.

## Still stuck

If **Activate License** continues to fail after checking the **Customer Portal** (for `GRABWPPRO-` keys) or **My Downloads** on WPBay (for WPBay purchase codes), send the exact error message (without sharing your full key or purchase code publicly) and your **Tenancy > Status** information. See [What to send when you ask for help](/help/getting-help).

## Related

- [Licence](/manage-sites/licence)
- [Pro settings](/manage-sites/pro-settings)
- [What to send when you ask for help](/help/getting-help)
