# Couchwand

Self-hosted web remote for Apple TV. Source, docs and releases:
<https://github.com/bhandarisaurav/couchwand>

This folder only deploys it: `docker-compose.yml` runs the latest published release,
settings go in `.env` (see `.env.example`), pairings live in `data/` (git-ignored).

```sh
docker compose pull && docker compose up -d
```

To upgrade to a new release, run the same command again.
