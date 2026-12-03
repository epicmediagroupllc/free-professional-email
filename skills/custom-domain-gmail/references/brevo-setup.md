# Path B: Brevo free SMTP relay

Check Brevo's current free-plan daily sending limit before quoting it.

1. The user signs up for Brevo (Sign up with Google is easiest) and picks the Free plan. Company name = their business.
2. Brevo → Settings → Senders, domains, IPs → Domains → Add a domain → enter the root domain → skip the branded subdomain → choose **Manual** setup. Manual setup avoids giving Brevo ongoing access to Cloudflare.
3. Copy the four records Brevo shows into Cloudflare DNS:
   - TXT `@` → `brevo-code:...` (the same code for every domain in one Brevo account)
   - CNAME `brevo1._domainkey` → `b1.<domain-with-dashes>.dkim.brevo.com`, **DNS only**
   - CNAME `brevo2._domainkey` → `b2.<domain-with-dashes>.dkim.brevo.com`, **DNS only**
   - TXT `_dmarc` → `v=DMARC1; p=none; rua=mailto:rua@dmarc.brevo.com`. If a `_dmarc` record already exists, edit it instead of adding a second one.
   Always copy the exact values Brevo shows; the patterns above are only for checking.
4. In Brevo, click **Verify records** (all four should match), then **Authenticate domain**.
5. Brevo → Settings → SMTP & API: note the SMTP server (smtp-relay.brevo.com), port (587) and Login (ends in @smtp-brevo.com). The user clicks **Generate SMTP key**, names it "Gmail" and copies it; it is shown only once. Leave "block unauthorized IPs" off, because Gmail sends from many IPs.
6. For more domains, repeat steps 2 to 4. One SMTP key works for all of them.

In Gmail's "Send mail as" form, the username is the Brevo Login and the password is the SMTP key.
