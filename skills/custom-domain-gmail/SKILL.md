---
name: custom-domain-gmail
description: This skill should be used when someone wants to send and receive email from their own domain address in a free Gmail inbox without paying for Google Workspace, for example "set up email for my domain", "I want me@mybusiness.com in Gmail", "forward my domain email to Gmail", "send as my business address from Gmail", or "add a logo signature to my business email".
---

# Free Professional Email: Custom Domain in Gmail

Goal: the user receives mail at you@theirdomain.com in a free Gmail inbox and replies from that same address, at no monthly cost.

- **Receiving:** Cloudflare Email Routing (free) forwards the domain address to Gmail.
- **Sending:** Gmail "Send mail as" sends through an SMTP server: Gmail's own SMTP with a Google App Password (Path A), or Brevo's free SMTP relay when no App Password can be made (Path B).

Cloudflare, Google and Brevo change their screens and free-plan limits. Before quoting a limit or a menu path, check the provider's current help page and say if it has changed.

## Before starting

1. Ask which domain(s) and addresses (for example info@, hello@, owner name@) the user wants, and which Gmail inbox should receive them. Recommend keeping business mail in one inbox, separate from personal mail.
2. Confirm the domain's DNS is managed on Cloudflare. If not, the user moves the nameservers to Cloudflare (free plan) first; walk them through it from Cloudflare's current guide.
3. Ask permission before each step that changes something: DNS edits, account creation, Gmail settings.

## What the user does vs. what Claude does

The user always does these; Claude never does:
- Signing in, passwords and passkeys
- Turning on Google 2-Step Verification
- Creating accounts (Claude can point to the sign-up page)
- Generating and pasting any secret (App Password, SMTP key). Claude names the screen and field; the user pastes the value.
- Choosing two-factor authentication for Brevo (recommend turning it on, since the account can send as their business)

If a browser tool is available and the user is signed in, Claude may make the non-secret settings changes itself with the user's OK: Cloudflare routing and DNS records, the Brevo domain setup, and reading Gmail settings. Otherwise, guide the user click by click.

Never store passwords, keys or verification codes anywhere: not in files, notes or memory.

## Step 1: Cloudflare Email Routing (receiving)

1. Cloudflare → the domain → Email → Email Routing. Enable it; Cloudflare adds its MX and SPF records.
2. Destination addresses: add the Gmail address. The user clicks the verification email.
3. Routing rules: one rule per address (for example info@domain → name@gmail.com). Leave catch-all off or on Drop unless the user wants it.
4. Check: each rule shows Active, and the SPF TXT record exists.

## Step 2: Choose the sending path

**Path A, Gmail SMTP + App Password**: use when the Google account can turn on 2-Step Verification.
- The user turns on 2-Step Verification, then creates an App Password in their Google Account security settings.
- SMTP settings: smtp.gmail.com, port 587, username = the full Gmail address, password = the App Password, TLS.
- In Cloudflare DNS, add `include:_spf.google.com` to the root SPF TXT record, before `~all`.
- Known blocker: right after a password reset or account recovery, Google may refuse security changes for a day or two. Don't keep retrying; switch to Path B.

**Path B, Brevo free SMTP relay**: use when no App Password is possible. Full steps and DNS records: `references/brevo-setup.md`.

## Step 3: Gmail "Send mail as" (the user does this, Claude guides)

1. Gmail → Settings → Accounts and Import → Send mail as → Add another email address. Enter the name and the domain address; leave "Treat as an alias" checked.
2. Enter the SMTP server, port 587, username and password from the chosen path, with TLS. If authentication fails, the usual cause is a space pasted before or after the key.
3. The user clicks the confirmation email, which arrives through the Cloudflare forwarding.
4. Set "Reply from the same address the message was sent to", and make the main business address the default if the user wants.

## Step 4: Branded signature (optional)

Each business address can get its own signature, so changing the From address switches the signature automatically. See `references/signature.md`.

## Troubleshooting

- **New address missing from the From list:** refresh Gmail or open a new compose window after confirming; check the user is in the right Gmail account (several may be signed in).
- **DKIM records failing:** CNAME records for DKIM must be DNS only (grey cloud) in Cloudflare, not Proxied.
- **Two DMARC records:** a domain may have only one `_dmarc` TXT record. Edit the existing one instead of adding another.
- **Lost Brevo SMTP key:** generate a second key; never delete the one already in use, or that address stops sending.
- **Wrong record type saved:** Cloudflare's type dropdown can be fiddly. Check type, name, target and proxy setting before saving.

## Wrap-up

- Send a test from each address to an outside inbox; confirm it doesn't land in spam or show "on behalf of".
- Give the user a short summary: which addresses forward where, the sending path, where the SMTP key is managed, which signature goes with which address, and any daily sending limit on the free plan (bulk newsletters belong in an email marketing service, not Gmail).
