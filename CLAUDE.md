# ocular — repo overview

Camera-vision detector over a Raspberry Pi camera feed (synthetic source
off-Pi). Currently counts cat-wheel revolutions; the detector layer is
pluggable. Sibling in eetu's homebrew family ([halo](../halo), [chat](../chat),
[scribe](../scribe), [raspi-dashboard](../raspi-dashboard)) — shares the design
system; first **Python**-backed app and first **Svelte** frontend.

## Layout

```
backend/         Python FastAPI + picamera2 (Pi) / synthetic source (dev), SQLite
frontend/        Svelte 5 + Vite SPA (raw Svelte, not SvelteKit)
.claude/skills/  ocular-design skill (visual language, brand)
docs/            user docs: setup on a Pi, configuration + API
Dockerfile       multi-stage: node build + Python runtime, WITHOUT picamera2
```

Per-area instructions in `backend/CLAUDE.md` and `frontend/CLAUDE.md`.
Backend conventions are the family's `python-service` pattern.

## Deploy

v1 is a sandboxed native systemd service on the Pi (`tasks/ocular.py` + `tasks/camera.py`
in the [raspi](../raspi) repo), because picamera2 needs `/dev/*` directly. `release.yaml`
publishes the tarball it installs: backend source + built SPA, as a rolling `main`
prerelease and pinned `v*` releases. The image is for a later podman-quadlet cutover. Until
libcamera is wired into it, it serves only the synthetic source.

## Conventions

- **Auth at the edge.** Behind oauth2-proxy (Traefik). Trusts
  `X-Auth-Request-User` / `-Email`; `/status` is unauthenticated (liveness probe).
- **3-layer config.** Code defaults (`Config` dataclass) → deploy base JSON
  (`OCULAR_CONFIG`, re-rendered per deploy) → runtime UI overrides (SQLite
  `meta.config_overrides`, deep-merged so they survive redeploys).
- **Synthetic fallback.** Off-Pi, `picamera2` import fails gracefully and
  `camera.py` serves a synthetic moving-marker through the same frame loop — dev
  the detector + UI on a Mac with no hardware.
- **Latest-frame only.** Capture thread keeps just the newest frame (no queue
  backlog when encoding/serving lags).
- **Rebaseable count.** Revolution count persists in SQLite (table `rev`,
  tagged per source); the displayed counter resets via
  `POST /api/detectors/revolution/reset` without dropping history.
- **Lazy MJPEG.** `GET /stream.mjpg?mask=1` encodes JPEG frames (optional ROI/
  line overlays) only while a viewer is connected.

## Working on this repo

- Backend `:8099` (`OCULAR_BIND`), synthetic source, no picamera2 needed:
  `cd backend && OCULAR_STATE_DIR=data uv run ocular`. The default state dir is
  `/var/lib/ocular`, which a normal user can't create, and startup then fails.
- Frontend dev `:5173`: `cd frontend && yarn && yarn dev`; Vite proxies `/api`
  and `/stream.mjpg` to `:8099`.
- Key env: `OCULAR_BIND`, `OCULAR_STATE_DIR`, `OCULAR_DB`, `OCULAR_CONFIG`,
  `OCULAR_STATIC_DIR`. See `backend/src/ocular/config.py`.

## Known gaps

- `?mask=1` renders with the manual `threshold`, while the detector uses the auto
  threshold when that is on. The mask then differs from what is counted.
- `detectors.REGISTRY` is not read anywhere: `Pipeline.__init__` creates
  `RevolutionDetector` directly, and the config API is revolution-specific.
- `wheel_circumference_m` has no control in the UI.
- The synthetic source counts two per sweep with the default config: its bar fills the whole
  ROI, Otsu returns 0 for a uniform region, and the coverage drops to 0 in the middle.

## Out of scope (for now)

- Detectors beyond revolution (motion/face/object are planned, not built)
- Hall-GPIO input (config stub exists, disabled)
- Persistent login / per-user prefs (edge auth only)

If a feature crosses into those areas, raise it before implementing.
