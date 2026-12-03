# Free Professional Email

A Claude plugin that sets up a professional email address on your own domain (you@yourbusiness.com) inside a free Gmail inbox, with no Google Workspace subscription.

## What it does

| Step | How |
| --- | --- |
| Receive mail at your domain | Cloudflare Email Routing forwards it to your Gmail (free) |
| Send from your domain | Gmail "Send mail as" through Gmail's SMTP or Brevo's free SMTP relay |
| Pass spam checks | Walks you through the SPF, DKIM and DMARC records |
| Look professional | Optional branded signature with your logo |

Try saying: "Set up info@mybusiness.com in my Gmail."

## How it works

- You stay in control: you sign in, create accounts and paste any passwords or keys yourself. Claude never asks you to share them.
- Claude asks before every change to your DNS or Gmail settings.
- Provider screens and free-plan limits change, so Claude checks current help pages along the way.

## Install

In Claude Code:

```
/plugin install free-professional-email --marketplace epicmediagroupllc/free-professional-email
```

## Requirements

- A domain name whose DNS is (or can be moved) on Cloudflare's free plan
- A Gmail account
- Optional: a browser tool, so Claude can make the non-secret settings changes for you

## Privacy

This plugin contains instructions only. It runs no servers and collects, stores or sends no data of its own. Passwords, keys and codes are never saved.

Full privacy policy: https://epicmediagroup.live/plugins-privacy.html

## Author

Created by Wes Guerrier, Epic Media Group, LLC: https://epicmediagroup.live

## License

MIT. See LICENSE.
