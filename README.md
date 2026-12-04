# Ekklesia test fixtures

Released files that Ekklesia's CI downloads as test inputs, kept here byte for byte. Each release
holds one earlier released artifact together with everything its license policy requires to travel
with it (Ekklesia ADR 0055: corresponding source for native redistributables). Nothing here is built
or changed; a consuming test pins each file's SHA-256.

| Release | What | Used by |
| --- | --- | --- |
| `signage-0.2.0` | The Signage 0.2.0 Module Package (linux-x64-glibc), its corresponding source, and their notices | Ekklesia's `deploy-smoke` upgrade scenario (`scripts/smoke-deploy.sh`) |
