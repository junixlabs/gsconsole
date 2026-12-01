# gsconsole — Google Search Console CLI (curl-first)

A sibling of [gsheet](https://github.com/junixlabs/gsheet) and [gads](https://github.com/junixlabs/gads): a single bash script for reading and writing Google Search Console from the terminal or Claude Code.

- **Auth:** service account key at `~/.config/gsconsole/sa.json` (chmod 600). The script signs a JWT with the `webmasters` scope and exchanges it for a token valid for about 1 hour.
- **Deps:** `curl`, `jq`, `openssl`.
- **Key:** override it with `GSC_KEY` if you need a different one. **Never commit the key.**

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/junixlabs/gsconsole/main/gsconsole -o ~/.local/bin/gsconsole && chmod +x ~/.local/bin/gsconsole
```

Create a service account in a Google Cloud project with the *Google Search Console API* enabled, download its JSON key, then:

```bash
mkdir -p ~/.config/gsconsole && mv key.json ~/.config/gsconsole/sa.json && chmod 600 ~/.config/gsconsole/sa.json
```

## Required step: add the SA to the property

The service account sees no property until it is added as a user:

1. Run `gsconsole whoami` to get the SA email.
2. In Search Console, pick the property → **Settings → Users and permissions → Add user**.
3. Enter the SA email and choose **Full** permission. Full is enough to read data, inspect URLs, and submit sitemaps.
4. Run `gsconsole sites` to confirm the property shows up.

## Property id

| Property type | SITE |
|---|---|
| Domain property (DNS verification) | `sc-domain:example.com` |
| URL prefix | `https://example.com/` (keep the trailing `/`) |

## Common tasks

- List properties: `gsconsole sites`
- Clicks and impressions by query or page: `gsconsole query <SITE> <start> <end> page 50`
- Check whether a URL is indexed and what Google picked as canonical: `gsconsole inspect <SITE> <URL>`
- Submit a sitemap after a migration: `gsconsole sitemap-submit <SITE> https://example.com/sitemap.xml`
- Anything else: `gsconsole api <METHOD> <PATH|URL> [BODY]`

Run `gsconsole help` for the full syntax.

## Limits

- Data lags about 2–3 days. The API returns at most 25,000 rows per query.
- URL Inspection allows about 2,000 calls per day per property.
- `site-add` only adds the property. It still has to be verified (via DNS TXT or similar) before it can be used.
