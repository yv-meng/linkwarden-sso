# Linkwarden Bookmark Hub (linkwarden-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Linkwarden.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/status` probes the configured upstream Linkwarden
  `/api/v1/health` endpoint (default `http://127.0.0.1:3000`).
- **Webhook bridge**: `POST /v2/proxy/linkwarden-sso/api/webhook` normalizes Linkwarden event
  payloads (`type`/`action` or `event` strings; `link`/`collection`/`tag`/`user`/`data` blocks):
  - links: `link-created`/`link-updated`/`link-archived`/`link-favorited`/`link-pinned` (low),
    `link-deleted`/`link-event` (medium), `link-failed` (high)
  - collections / tags: `collection-created`/`collection-updated`/`tag-created`/`tag-updated` (low),
    `collection-deleted`/`tag-deleted` (high/medium)
  - sharing: `share-created`/`share-updated` (medium), `share-deleted` (high)
  - users / auth: `user-created`/`user-updated` (medium), `user-deleted`/`login-failed` (high), `login-success` (low)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=linkwarden-sso --name="Linkwarden Bookmark Hub" \
  --adapter=linkwarden --upstream=http://127.0.0.1:3000 \
  --repo=https://github.com/yv-meng/linkwarden-sso --version=1.0.0
python3 test_deb_local.py linkwarden-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/linkwarden-sso.sock` | TOS platform proxy |
| `/usr/local/linkwarden-sso/data`, `logs` | config + audit logs |
| system user/group `linkwarden-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
