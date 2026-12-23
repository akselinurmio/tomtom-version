# TomTom Map Version Checker

Get latest TomTom map version and follow version changes.

## Overview

Cloudflare Worker that:

- Fetches the latest TomTom map version from their help page
- Stores version data in KV storage
- Publishes the version change log as an Atom feed at [`/feed.xml`](https://tomtom-version.akseli.workers.dev/feed.xml)
- Runs hourly via cron trigger

## Deployment

Live at: https://tomtom-version.akseli.workers.dev/

## Development

```bash
npm install
npm run dev
npm run deploy
```
