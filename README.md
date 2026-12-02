# sim-ip-phone

I had an old Huawei MediaPad T3 7 (BG2-U01, Android 7.0, unrooted) sitting on my desk with a SIM card in it, already plugged into my Debian home server over USB. I wanted two things: get incoming calls and SMS forwarded to Discord (with a quick way to bounce OTPs to my main phone), and dial or answer calls from my browser over LAN or Tailscale.

## What works right now

`sim_notifier.py` watches the tablet over ADB (`dumpsys telephony.registry`, `dumpsys notification --noredact`, and `adb logcat -b events` to wake up fast) and sends incoming calls, missed calls, and SMS to Discord. No Android app needed on the tablet. It strips Huawei's duplicate pre-notification and 8-second repost spam, detects English and Bengali OTPs while ignoring carrier promos, and attaches a Resend button through a lightweight Discord bot Gateway thread (`wsproto`). Clicking Resend forwards the raw SMS text verbatim from the tablet SIM via `adb shell service call isms 7` so Android OTP autofill still catches it on my main phone.

`ip_caller.py` serves a local HTTPS web dialer (`static/index.html`) on port 5444 with PIN + HMAC cookie auth and a LAN/Tailscale IP allowlist. From the browser I can dial, answer, hang up, send DTMF, and talk two-way over WebSockets.

Both run under `systemd --user` on Debian.

## Moving call audio to Bluetooth HFP

I originally wired the tablet's 3.5mm jack into the server's Realtek ALC897 Line In and Line Out through a TRRS splitter. That failed because of the tablet's Spreadtrum audio HAL and a 50 Hz ground loop (full notes in [`why-35mm-failed.md`](why-35mm-failed.md)).

Dropping in a cheap Realtek USB Bluetooth 5.1 dongle fixed it completely. Pairing the tablet over Bluetooth HFP (`HeadsetService`) lets PipeWire expose dynamic `bluez_input` and `bluez_output` SCO nodes whenever a call goes `OFFHOOK`, and `ip_caller.py` bridges them with `pw-cat` at 16 kHz raw PCM. No analog hum, clean two-way voice.

One annoying Debian headless gotcha: WirePlumber disables BlueZ monitoring when your user does not own the physical login seat, and `lightdm` spawns its own WirePlumber on the login screen that steals the Bluetooth HFP socket (`Address already in use`). To make it work headless under my user account I had to disable `monitor.bluez.seat-monitoring` (and enable `hfp_hf`) in `~/.config/wireplumber/wireplumber.conf.d/51-bluez-hfp.conf`, and disable `monitor.bluez` for `lightdm` in `/var/lib/lightdm/.config/wireplumber/wireplumber.conf.d/51-disable-bluez.conf`.

## Audio delay breakdown

On LAN, the software + Bluetooth pipeline adds roughly 300 to 480 ms round-trip on top of normal GSM carrier delay. Totally fine for normal calls, just a slight walkie-talkie feel if both people talk at the exact same time.

Where the delay comes from in the current code:

- Browser mic to tablet SIM (TX, roughly 120 to 230 ms one-way): 40 ms browser `AudioWorklet` frame (640 samples at 16 kHz), 2 to 10 ms LAN WebSocket, 0 to 40 ms Python `asyncio.Queue` buffering, 40 to 62 ms `pw-cat --latency 40ms` plus PipeWire's 1024-sample quantum at 48 kHz (21.3 ms), and 40 to 80 ms over the Bluetooth HFP SCO air link.
- Tablet SIM to browser speaker (RX, roughly 160 to 250 ms one-way): 40 to 80 ms Bluetooth HFP SCO air link, 60 to 100 ms `pw-cat --latency 40ms` + 40 ms `readexactly(2560)` frame + PipeWire quantum, 2 to 10 ms LAN WebSocket, and a 60 ms browser jitter buffer (`nextPlayTime = now + 0.06`, capped at 240 ms drift).

## Files

- `sim_notifier.py` - ADB call/SMS watcher, English/Bengali OTP detector, and Discord bot with Resend button
- `ip_caller.py` and `static/index.html` - HTTPS web dialer, ADB control plane, and 16 kHz WebSocket to PipeWire BT HFP / ALSA bridge
- `why-35mm-failed.md` - post-mortem on why the 3.5mm analog wiring failed on the Spreadtrum HAL
- `debug/buzz_analyze.py` - Goertzel frequency check I wrote to confirm the 50 Hz mains hum and harmonics
- `debug/watch_3min.py` and `debug/plug_watch.py` - correlated ADB, ALSA, and `ACTION_HEADSET_PLUG` watchers used while debugging
- `config.env.example` and `caller.env.example` - config templates (copy to `config.env` / `caller.env` with `chmod 600`)

## Quick setup

1. Plug in an Android device with USB debugging enabled and verify `adb devices` shows it.
2. Pair and trust the device over Bluetooth (`bluetoothctl`) so PipeWire handles HFP. On a headless Debian box with LightDM, disable seat-monitoring for your user and disable BlueZ in LightDM's WirePlumber config.
3. Copy `config.env.example` to `config.env` and set your Discord bot token, channel ID, allowed user ID, and resend numbers (`chmod 600 config.env`).
4. Copy `caller.env.example` to `caller.env`, set `AUDIO_BACKEND=bt_hfp` and `BT_DEVICE_MAC`, run `python3 ip_caller.py set-pin <PIN>`, and generate a self-signed cert in `certs/`.
5. Run `python3 sim_notifier.py self-test` and `python3 ip_caller.py self-test`.
