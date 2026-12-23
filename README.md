# Perceivo status (fallback)

The Perceivo status page, hosted on GitHub Pages and kept outside Azure so it stays up when the
platform is down. Only the owner pushes here.

## Post an update (about 2 minutes, works from the GitHub mobile app)

1. Open `status.json` and click the pencil icon.
2. Set `state` to `operational`, `degraded`, `partial_outage`, `major_outage` or `maintenance`,
   then set `title`, set `updated_at` to the time now in UTC, and set the `state` of each
   component that is affected.
3. Add an update at the top of `updates` (template below). Never delete an earlier update;
   correct it with a new one.
4. Commit to `main`. The page refreshes within about 2 minutes.
5. When the incident is resolved, add a `resolved` update and set `state` back to `operational`.

## Update template

```json
{"at": "2026-12-23T15:04:00Z", "status": "investigating", "text": "We are investigating failed runs on the API. Next update within 60 minutes."}
```

`status` is one of `investigating`, `identified`, `monitoring` or `resolved`.
