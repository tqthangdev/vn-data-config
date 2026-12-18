# vn-data-config

Runtime configuration for the VN Data app (public, read by the app at startup).

`config.json`:

```json
{ "apiBaseUrl": "https://your-api.example.com" }
```

Edit `apiBaseUrl` and commit to point every installed app at a new API address
without releasing a new build. The app reads it on launch (GitHub caches raw
files for a few minutes) and applies a changed value on the next launch.

This repository is public: never put secrets in it, and only `https://` URLs
are accepted by the app.
