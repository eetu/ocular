# Running ocular on a Raspberry Pi

This guide installs ocular next to a camera and gets the wheel counting. A Raspberry Pi
3 B+ is fast enough. You need Raspberry Pi OS and a camera that it supports.

The Docker image `ghcr.io/eetu/ocular` is not an alternative for this. It can't reach the
camera, and shows only the test picture.

## Install

1. Install the camera libraries, and check that the camera is found:

   ```sh
   sudo apt install python3-picamera2 python3-pil python3-numpy python3-venv
   rpicam-hello --list-cameras
   ```

2. Download the latest build and unpack it:

   ```sh
   curl -fLO https://github.com/eetu/ocular/releases/download/main/ocular-main.tar.gz
   sudo mkdir -p /opt/ocular
   sudo tar -xzf ocular-main.tar.gz -C /opt/ocular
   ```

3. Create a Python environment that can also use the system's camera libraries:

   ```sh
   sudo python3 -m venv --system-site-packages /opt/ocular/.venv
   sudo /opt/ocular/.venv/bin/pip install fastapi uvicorn
   ```

4. Start ocular:

   ```sh
   cd /opt/ocular/src && sudo env OCULAR_STATIC_DIR=../dist ../.venv/bin/python -m ocular
   ```

Open `http://<pi>:8099`, with the address of the Raspberry Pi in place of `<pi>`. If the
header says **synthetic**, ocular didn't find the camera library and is showing the test
picture.

To keep ocular running, start it from a systemd service.
[tasks/ocular.py](https://github.com/eetu/raspi/blob/main/tasks/ocular.py) in the raspi
repository has a complete one that limits what the process may touch on the machine.

## Place the tape and the box

1. Put a strip of black tape across the light rim of the wheel. On a dark rim, use light
   tape and turn off **marker is dark**.
2. Press **show** to see the camera picture, and turn it upright with the rotate button.
3. Drag the orange box onto the path of the tape. A tall, narrow box along the direction
   of travel works best, because the tape then stays in it for several frames.
4. Spin the wheel by hand and follow **coverage now**. Set the coverage trigger between
   the reading of the empty box and the reading when the tape passes.

Each control has a short explanation beside it. If turns are missed when the cat runs
fast, raise **capture fps** first.

**Show threshold mask** displays the picture in black and white, as the counter would
split it. The mask always uses the manual threshold. With **auto threshold** on, the
counter may therefore see something slightly different.

## Show distances

ocular shows distances once it knows how far the rim travels in one turn. Measure around
the rim in metres and send the number to ocular, since the page has no field for it:

```sh
curl --json '{"wheel_circumference_m": 2.8}' http://<pi>:8099/api/detectors/revolution/config
```

## Reset the counter

**Reset count** sets the large number to zero. The history and the lifetime total stay.
