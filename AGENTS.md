# USB Port Gateway

Turns a Raspberry Pi into a network gateway for USB serial devices and test instruments, over raw TCP, RFC 2217, ESPHome or USBTMC. Meant as a generic device, for Home Assistant users and others.

## Commands

There are no automated tests and no linter. Run these from the repo root on the Mac:

- Check Python syntax: `.venv/bin/python -m py_compile gui/*.py usbtmc/*.py udev/*.py`
- Check the install script's syntax: `bash -n setup/install.sh`
- Build the ESPHome program: `tools/prepare-components.sh && (cd esphome && ../.venv/bin/esphome compile usb-port-gateway.yaml)`
- Run the web GUI without a Pi, with every path in a scratch folder:

  ```sh
  T=$(mktemp -d); mkdir "$T"/{cfg,s2n,dev,usb,esp}
  UPG_CONFIG_DIR=$T/cfg UPG_SER2NET_DIR=$T/s2n UPG_DEV_DIR=$T/dev UPG_USB_DIR=$T/usb \
    UPG_ESPHOME_DIR=$T/esp UPG_USBTMC_CONFIG=$T/usbtmc.json \
    .venv/bin/python gui/usb_port_gateway_gui.py --host 127.0.0.1 --port 18080
  ```

  It logs that restarting a port failed, since there is no systemd. That's expected.

`tools/build-esphome.sh` and `setup/install.sh` only run on a Pi.

## Gotchas

- Breaking changes are allowed. Don't add migrations or compatibility code, and don't assume an existing Home Assistant setup.
- `components/` is generated and git-ignored, and `prepare-components.sh` deletes it first. Make lasting changes in `patches/host-uart-load-settings.patch`.
- The patch is made against the ESPHome version in `tools/build-esphome.sh`. Change both together, and keep `.venv` on the same version.
- Never reload ser2net with SIGHUP: 4.6.4 crashes when a changed port is in use. Each port has its own ser2net, which is restarted instead.
- The GUI's settings win: at start it rewrites the ports' ser2net configs.
- The code says "socket" for what the GUI and docs call a "port".
- `theme.css`, `app.css`, `theme.js` and `app.js` in `gui/static` are unchanged copies from `Web_Bergdahl_Template`. Put the gateway's own changes in `gui.css` and `gui.js`.

## Documentation

- How it works inside, and what the ESPHome patch does: `docs/development.md`
- Tested hardware: `docs/test-results.md`
