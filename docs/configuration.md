# Configuration and API

ocular gets its settings from three places. A later one overrides an earlier one:

1. The defaults listed below.
2. A JSON file, by default `/etc/ocular/config.json`. ocular only reads it. If the file
   is missing or isn't valid JSON, the defaults are used without a message.
3. Changes made on the web page or through the API. They are saved in ocular's database,
   so they survive a new version and a new configuration file.

A value changed on the page therefore hides the same value in the file from then on. To
go back to the file, stop ocular and delete the saved changes:

```sh
sudo sqlite3 /var/lib/ocular/ocular.db "DELETE FROM meta WHERE k = 'config_overrides'"
```

## The configuration file

Include only the values you want to change:

```json
{
  "camera": { "rotation": 180 },
  "detectors": { "revolution": { "wheel_circumference_m": 2.8 } }
}
```

### `camera`

| Key | Default | Meaning |
| --- | --- | --- |
| `width`, `height` | 640, 480 | Picture size in pixels |
| `fps` | 15 | Pictures per second while something moves |
| `idle_fps` | 4 | Pictures per second after four still seconds, to spare the Pi. 0 keeps the full rate |
| `rotation` | 0 | 0, 90, 180 or 270 degrees. Use 180 for a camera that hangs upside down |

### `detectors.revolution`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Turns the counter on |
| `roi` | `[280, 160, 60, 220]` | The box as x, y, width and height, in pixels of the rotated picture |
| `marker_is_dark` | `true` | `false` for light tape on a dark rim |
| `auto_threshold` | `true` | Chooses the line between tape and rim from each picture, so it follows the light |
| `auto_threshold_max` | 60 | The highest value that may be chosen automatically. A higher one can make spokes count as tape |
| `threshold` | 60 | Manual line between dark and light, 0 to 255. Used when `auto_threshold` is off |
| `min_coverage` | 0.12 | Share of the box that has to look like tape, 0 to 1 |
| `debounce_frames` | 3 | Pictures in a row that must agree before the tape counts as present or gone |
| `wheel_circumference_m` | 0 | Distance of one turn in metres. 0 hides distances |

The file can also have a `detectors.hall` section for a magnetic sensor. The sensor isn't
supported yet, so the section has no effect.

## Environment variables

| Variable | Default | Meaning |
| --- | --- | --- |
| `OCULAR_BIND` | `0.0.0.0:8099` | Address and port to listen on |
| `OCULAR_CONFIG` | `/etc/ocular/config.json` (image: `/data/config.json`) | The configuration file |
| `OCULAR_STATE_DIR` | `/var/lib/ocular` (image: `/data`) | Folder for the database. ocular must be able to write to it |
| `OCULAR_DB` | `ocular.db` in the state folder | The database file |
| `OCULAR_STATIC_DIR` | `./dist` (image: `/app/dist`) | Folder with the built web page |

## API

| Request | Answer |
| --- | --- |
| `GET /status` | Shows that ocular is running, and whether it uses the test picture |
| `GET /stream.mjpg` | The camera picture as MJPEG, at most 12 pictures per second. `?mask=1` gives the black and white version |
| `GET /api/state` | Count, speed, distance and current readings |
| `GET /api/stats` | Totals for today and for all time |
| `GET /api/history` | Turns per `bucket` (`hour` or `day`) over the last `hours`, by default 24 |
| `GET /api/sessions` | Separate runs over the last `hours`. A pause longer than `gap` seconds starts a new run, by default 30 |
| `GET /api/config` | The settings in use |
| `GET /api/me` | The user and email that a sign-in proxy has passed on |
| `POST /api/detectors/revolution/config` | Changes any of the `detectors.revolution` settings |
| `POST /api/detectors/revolution/reset` | Sets the visible count to zero and keeps the history |
| `POST /api/camera/config` | Changes `rotation`, `fps` or `idle_fps` |

ocular stores one row for every turn, with its time and speed. It never stores pictures.
