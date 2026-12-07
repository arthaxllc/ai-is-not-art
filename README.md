# AI Is Not Art: Sticker Printer

A Raspberry Pi kiosk that generates stickers with OpenAI's image API and prints them on a PixCut S1 vinyl cutter. Press a physical button, the Pi generates a batch of stickers in parallel (3 by default), [PixCut-App](https://github.com/arthaxllc/PixCut-App) lays them out, prints and cuts them, and the LED flashes green.

Runs as a systemd service next to PixCut-App on the same Pi.

---

## How It Works

```
Button press → WORKING (LED hue-fades)
    ↓
Generate stickers_per_run PNGs in parallel via OpenAI API
    ↓
Autocrop + binarize alpha + resize each PNG
    ↓
PixCut-App layout (nesting on sheet) + print + cut
    ↓
SUCCESS (3× green flash) or ERROR (5× red flash)
    ↓
IDLE (dim white)
```

Generated files live in a tmpfs temp directory and are overwritten and deleted after each run (and on startup). Logs go to `run-logs/` and `app.log`.

---

## Hardware

### Button: ChromaTek WS2812 illuminated momentary push button

| Button Pin | Pi Pin | BCM |
|------------|--------|-----|
| NO (normally open) | GPIO | 17 |
| C (common) | GND | n/a |
| DIN (LED data) | GPIO | 18 |
| VDD (LED power) | 5V | n/a |
| GND (LED ground) | GND | n/a |

- DOUT (LED chain-out): leave unconnected (single LED, no chain)
- GPIO 18 is used for the WS2812 because it supports DMA-driven PWM; GPIO 12 also works
- The button input uses gpiozero with the internal pull-up (the NO contact pulls the pin low on press)

### Why the service runs as root

`rpi_ws281x` uses DMA-driven PWM on GPIO 18, which needs kernel-level access. On a dedicated kiosk device this is the simplest approach.

---

## Directory Layout

```
ai-is-not-art/
├── main.py               # event loop, state machine
├── config.py             # TOML config loader + dataclass defaults
├── config.example.toml   # safe configuration template
├── config.toml           # local configuration (ignored by Git)
├── hardware.py           # button (gpiozero) + WS2812 LED (rpi_ws281x), with mock fallbacks
├── prompt_gen.py         # prompt pool sampling with cross-run anti-repeat
├── image_gen.py          # parallel OpenAI image generation (asyncio)
├── printer.py            # PixCut-App layout + print integration
├── requirements.txt
├── justfile              # bootstrap and syntax-check recipes
├── ai-is-not-art.service # systemd unit (runs as root)
├── deploy.sh             # one-command deploy to Raspberry Pi
├── AGENTS.md, CLAUDE.md  # instructions for coding agents
└── docs/agent-contract.md
```

PixCut-App must be checked out next to this repo (`../PixCut-App/`). `deploy.sh` looks for it there (override with `PIXCUT_DIR`), and on the Pi this app imports PixCut-App's Python API through `sys.path`, so PixCut-App needs no changes.

---

## Local Checks

These need [`just`](https://github.com/casey/just) and run on any machine (the justfile uses `zsh`):

```bash
just bootstrap   # create .venv and install requirements.txt
just check       # py_compile every module (same as `just build`)
```

There is no automated test or lint suite; `just test` and `just lint` exit with an error on purpose.

`printer.py` also needs Pillow and PixCut-App's own dependencies. `requirements.txt` doesn't list them; on the Pi, `deploy.sh` installs PixCut-App's `requirements.txt` into this app's venv.

---

## Configuration: config.toml

Copy `config.example.toml` to `config.toml` before deploying, then set `openai.api_key` locally. `config.toml` is ignored by Git and must never be committed. `main.py` reads `config.toml` from the current directory; any key you leave out uses the default from `config.py`.

The "Default" column is the `config.py` default. The "Example" column is what `config.example.toml` sets, where that differs.

### [openai]

| Key | Default | Example | Description |
|-----|---------|---------|-------------|
| `api_key` | `""` | | Your OpenAI API key; keep it only in ignored `config.toml` |
| `model` | `"gpt-image-1"` | | Image generation model |
| `size` | `"1024x1024"` | | Output image size |
| `timeout_s` | `120` | | Per-request timeout in seconds |
| `retry_count` | `2` | | Retry attempts on failure |
| `stickers_per_run` | `3` | `2` | Images to generate per button press |
| `min_stickers_to_print` | `1` | | Minimum successful images needed to go on to printing (0 turns the check off) |

### [gpio]

| Key | Default | Example | Description |
|-----|---------|---------|-------------|
| `button_pin` | `17` | | BCM pin for button NO contact |
| `led_pin` | `18` | | BCM pin for WS2812 DIN; must be GPIO 18 or 12 |
| `led_brightness` | `128` | `255` | LED brightness, 0 to 255 |

### [pixcut]

| Key | Default | Example | Description |
|-----|---------|---------|-------------|
| `app_path` | `"/home/sticker/pixcut-app"` | `"/home/pi/pixcut-app"` | Path to PixCut-App on the Pi |
| `log_dir` | `"/home/sticker/ai-is-not-art/run-logs"` | `"/home/pi/ai-is-not-art/run-logs"` | Where PixCut session logs go |
| `dpi` | `300` | | Print/cut resolution |
| `margin_mm` | `2.0` | | Margin between stickers and sheet edge (mm) |
| `padding_mm` | `3.0` | `2.0` | Padding between stickers (mm) |
| `left_margin_mm` | `3.0` | `5.0` | Extra left margin for media leader (mm) |
| `kp` | `42` | `35` | Knife pressure (42 = PixCut default, 35 = Oracal vinyl) |
| `sticker_max_mm` | `50.0` | `65` | Maximum sticker dimension after resize (mm) |
| `alpha_threshold` | `128` | | Alpha pixels below this become fully transparent (removes drop shadows) |
| `bg_image_path` | `""` | | Absolute path to a background image (printed but not cut); empty = white |

### [app]

| Key | Default | Example | Description |
|-----|---------|---------|-------------|
| `tmp_dir` | `"/dev/shm/ai-is-not-art"` | | Temp directory for generated PNGs and layout files (tmpfs) |
| `log_file` | `"/home/sticker/ai-is-not-art/app.log"` | `"/home/pi/ai-is-not-art/app.log"` | Application log file |
| `prompt_history_window` | `10` | `25` | How many recent picks per pool to avoid repeating |
| `debug_mode` | `false` | | `true` = load stickers into the PixCut kiosk canvas instead of printing |
| `kiosk_url` | `"http://localhost:8000"` | | PixCut kiosk API base URL (debug mode only) |

The paths in `[pixcut]` and `[app]` must match the Pi user you deploy as (see Deploying below).

---

## Debug Mode

Set `debug_mode = true` in `config.toml` to run without printing:

- Generated PNGs are copied into the PixCut-App `stickers/` directory (as `ai_gen_*.png`, replaced on the next debug run)
- They are loaded onto the kiosk canvas through its REST API
- Open the kiosk UI in a browser to preview the layout (see Network Security for how to reach it)
- You can trigger a manual print from the browser
- Nothing is printed or cut automatically

Use it to test the API key and prompt output, and to check the layout before using vinyl. Debug mode still needs the button: off the Pi, `hardware.py` swaps in a mock button that never fires, so the app starts and then just idles.

---

## Knife Pressure (kp)

Set `[pixcut] kp` in `config.toml`. The value is embedded in the PLT cut file sent to the printer; it is not a PixCut-App API parameter.

Typical values:
- `42`: PixCut default
- `35`: Oracal 651 vinyl (recommended starting point)

Adjust up if cuts don't go through, down if the blade drags or tears.

---

## LED Behavior

| State | Pattern |
|-------|---------|
| IDLE | Dim white, steady (10% brightness) |
| WORKING | Smooth full-spectrum RGB hue cycle |
| SUCCESS | 3× fast green flashes |
| ERROR | 5× fast red flashes |

After SUCCESS or ERROR, the LED returns to IDLE automatically.

---

## Deploying to Raspberry Pi

`deploy.sh` does the whole deploy in one command. Run it from this directory on your Mac, with PixCut-App checked out next to it.

**Prerequisites on Mac:**
- `rsync` (included with macOS)
- `sshpass` (optional, avoids repeated password prompts): `brew install sshpass`

**Prerequisites on Pi:**
- SSH enabled, Pi reachable on the network
- A user with sudo access. `ai-is-not-art.service` hard-codes `/home/sticker/ai-is-not-art`, so deploy as a user named `sticker` or edit the service file first.

### Environment variables

| Variable | Required | Meaning |
|----------|----------|---------|
| `PI_HOST` | yes | Pi hostname or address |
| `PI_USER` | yes | SSH user on the Pi; files go to `/home/$PI_USER/` |
| `PI_PASS` | no | Password for `sshpass`; set it in your shell only, never commit it |
| `SECURE` | no | `true` (default) or `false`, see Network Security |
| `PIXCUT_DIR` | no | PixCut-App checkout, if it isn't at `../PixCut-App` |

### Basic deploy (conference / secure mode)

```bash
PI_HOST=<pi-host> PI_USER=sticker ./deploy.sh
```

Use SSH keys when you can. If you need password authentication and have `sshpass`, export `PI_PASS` in your shell first.

### LAN mode (home / development)

```bash
SECURE=false PI_HOST=<pi-host> PI_USER=sticker ./deploy.sh
```

### What deploy.sh does

1. Rsyncs PixCut-App to `/home/$PI_USER/pixcut-app` and this repo to `/home/$PI_USER/ai-is-not-art` (skips `.venv/`, `__pycache__/`, `.git/`, `run-logs/`)
2. Installs system packages (`python3-venv`, `python3-dev`, `libusb-1.0-0`, `python3-lgpio`)
3. Adds `$PI_USER` to the `plugdev` group for USB access
4. Installs PixCut-App's udev rules for the printer
5. Creates or updates both Python venvs with their dependencies
6. Installs, enables and restarts the `pixcut-kiosk` systemd service (bound per `SECURE`)
7. Installs `ufw` and configures the firewall (see Network Security)
8. Installs, enables and restarts the `ai-is-not-art` systemd service
9. Checks that the kiosk API responds

> **Known issue:** `deploy.sh` copies `99-pixcut.rules` and `pixcut-kiosk.service` from the root of PixCut-App, but current PixCut-App keeps them in its `deploy/` folder. Until the script is updated, the remote setup step stops at the udev rules.

### After first deploy

Edit `config.toml` to set your OpenAI API key, then redeploy with the same command.

---

## Network Security

### SECURE=true (conference/public Wi-Fi, default)

- PixCut kiosk binds to `127.0.0.1` only (not reachable from LAN)
- ufw blocks port 8000 from the network
- SSH (port 22) stays open
- Loopback (`lo`) is allowed (needed for ai-is-not-art debug mode)
- Outbound connections are unrestricted (OpenAI API calls work)

### SECURE=false (home/development)

- PixCut kiosk binds to `0.0.0.0` (reachable from LAN)
- ufw allows port 8000 from any source
- Use this when you want to open the kiosk UI from another device on the network

### Accessing the kiosk UI from your Mac in secure mode

Use an SSH tunnel:

```bash
ssh -L 8000:localhost:8000 <pi-user>@<pi-host>
```

Then open `http://localhost:8000` in your browser on the Mac.

---

## Service Management

```bash
# View live logs
ssh <pi-user>@<pi-host> 'journalctl -u ai-is-not-art -f'
ssh <pi-user>@<pi-host> 'journalctl -u pixcut-kiosk -f'

# Restart services
ssh <pi-user>@<pi-host> 'sudo systemctl restart ai-is-not-art'
ssh <pi-user>@<pi-host> 'sudo systemctl restart pixcut-kiosk'

# Check status
ssh <pi-user>@<pi-host> 'sudo systemctl status ai-is-not-art'
ssh <pi-user>@<pi-host> 'sudo systemctl status pixcut-kiosk'

# View app log file
ssh <pi-user>@<pi-host> 'tail -f /home/<pi-user>/ai-is-not-art/app.log'
```

The `ai-is-not-art` service starts after `pixcut-kiosk` (for debug mode). Both restart automatically on failure.

---

## Troubleshooting

**LED not working**
- The service must run as root (`User=root` in the service file); rpi_ws281x needs DMA access
- Use GPIO 18 or 12 only; these are the DMA-capable PWM pins on the Pi

**Button not registering**
- Wire the NO contact to GPIO 17 and C to GND; do not use NC
- Check `journalctl -u ai-is-not-art` for `gpiozero` errors

**OpenAI errors / no images generated**
- Check `api_key` in `config.toml`
- `timeout_s = 120` is conservative; `gpt-image-1` can be slow at peak times
- The run still prints if at least `min_stickers_to_print` images succeeded

**PixCut not found / USB errors**
- The printer must be on and USB-connected before the service starts
- Check udev rules: `ls /etc/udev/rules.d/99-pixcut.rules`
- Check the plugdev group: `groups <pi-user>` (must include `plugdev`)
- The service runs as root, which bypasses USB permission issues anyway

**svgelements / shapely import errors**
- The ai-is-not-art venv needs PixCut-App's dependencies too
- Re-run `./deploy.sh`; it installs PixCut-App's `requirements.txt` (plus `shapely`) into the ai-is-not-art venv

**Background not printing**
- Set `bg_image_path` to an absolute path in `config.toml`
- The file must exist on the Pi, not just your Mac
- The background is composited at print time; it does not appear in the debug-mode canvas preview

**Knife not cutting through / tearing**
- Adjust `kp` in `config.toml`: higher cuts deeper, lower is lighter
- Oracal 651: start at 35, increase by 3 if it doesn't cut through
- Re-run `./deploy.sh` to push the updated config

---

## Prompt System

Each prompt is built by sampling from word pools under `[prompts]` in `config.toml`: `styles`, `compositions`, `tones`, `concepts`, `concept_families`, `sticker_shapes`, `wildcards`, `materialities`, `eras`, `render_modes`, `text_treatments`, `tensions`, `anti_defaults`, `political_modes` and `rare_modifiers`.

`config.py` ships default entries only for `styles`, `compositions`, `tones` and `concepts`; the other pools are empty until you fill them in. `config.example.toml` has no `[prompts]` section, so add one to `config.toml` to tune the output.

The sampler remembers the last `prompt_history_window` picks per pool to cut down on repeats between runs.

Every prompt includes a fixed suffix requiring the text "AI is not art" and "AI generated image", a transparent background, and a printable sticker silhouette.

---

## Background Images

Put a JPEG or PNG at the path set in `[pixcut] bg_image_path`. The background is:

- Resized to fit the full print sheet
- Composited behind all stickers at print time
- **Not cut**; only the sticker silhouettes are cut
- Not visible in the PixCut kiosk canvas preview (debug mode shows stickers only)

The PixCut-App `backgrounds/` folder on the Pi is a good place for it: `/home/<pi-user>/pixcut-app/backgrounds/`.
