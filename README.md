# ocular

ocular counts the turns of a cat exercise wheel with a Raspberry Pi camera. It needs no
sensor on the wheel, only a strip of black tape on the rim. A web page shows the count
and the speed as they happen, and how much the cat ran each day.

## What you get

- **Live view**: the number of turns, the speed, and the camera picture when you ask for
  it. You drag a box onto the path of the tape, and every change takes effect at once.
- **History**: turns per hour or per day, and each run with its length and speed. If you
  enter the size of the wheel, you see distances instead.

The camera has to see the tape, so counting pauses when the room is too dark.

The wheel counter is built as one detector among several that could share the camera.
Motion, face and object detection are planned.

## Keep it on your home network

ocular has no login. Anyone who can open the page can watch the camera and change the
settings, so don't expose it to the internet without something in front that asks for a
password. [SECURITY.md](SECURITY.md) describes one such setup.

## Try it without a camera

You need [uv](https://docs.astral.sh/uv/), Node and Yarn. Start the backend:

```sh
cd backend && OCULAR_STATE_DIR=data uv run ocular
```

Then start the web page in another terminal:

```sh
cd frontend && yarn && yarn dev
```

Open <http://localhost:5173>. Where there is no Raspberry Pi camera, ocular draws a test
picture instead. A dark bar moves across it, and the count goes up as the bar passes.

## Documentation

- [Running ocular on a Raspberry Pi](docs/setup.md): installing it, placing the tape and
  tuning the counter
- [Configuration and API](docs/configuration.md): every setting, where changes are saved,
  and the HTTP API

## Develop

Run `yarn validate` in `frontend/` and `uv run ruff check src` in `backend/` before you
commit. `./install-hooks.sh` sets up a git hook that runs most of this for you.

[CLAUDE.md](CLAUDE.md) describes how the code is organised.
