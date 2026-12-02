# Deploying Tiny Schiphol with rootless Podman Quadlets

Two containers in one pod:

| Container | Image | Role |
| --- | --- | --- |
| `tinyams-web` | `localhost/tinyams-web` (from `nginxinc/nginx-unprivileged:1.27-alpine`) | Serves `index.html`, `app.js`, `data.js` and `planes/` on port 8080, proxies `/api/(planes\|route\|aircraft)` to server.py |
| `tinyams-api` | `localhost/tinyams-api` (from `python:3.13-alpine`, UID 10001) | `server.py`: live data and parked-aircraft memory, on `127.0.0.1:8000` inside the pod only |

The pod publishes only port 8080. Both containers have a read-only root filesystem, no capabilities and
`no-new-privileges`. `parked.json` lives in the `tinyams-parked` volume, mounted at `/data`
(`PARKED_DIR=/data`).

nginx allows only the files the page needs and the three API paths. Everything else, such as `/server.py`,
`/.git/HEAD` and `/parked.json`, gets a 404. It sends the same security headers as `server.py` and hides
the upstream copies, so no header is sent twice. It forwards to server.py with `Host: 127.0.0.1:8000`,
because `host_ok()` in server.py rejects any other name.

## Files

```
deploy/
  Containerfile.web          nginx image
  Containerfile.api          server.py image
  nginx.conf                 nginx main config
  quadlet/
    tinyams.pod              pod, publishes 8080:8080
    tinyams-parked.volume    volume for parked.json
    tinyams-api.container
    tinyams-web.container
```

## Install (as the user that runs the service)

Run these from the repository root.

1. Build the images:

   ```bash
   podman build -f deploy/Containerfile.api -t localhost/tinyams-api:latest .
   podman build -f deploy/Containerfile.web -t localhost/tinyams-web:latest .
   ```

2. Install the Quadlets:

   ```bash
   mkdir -p ~/.config/containers/systemd
   cp deploy/quadlet/* ~/.config/containers/systemd/
   ```

3. Let the services run without a login session:

   ```bash
   sudo loginctl enable-linger "$USER"
   ```

4. Load and start:

   ```bash
   systemctl --user daemon-reload
   systemctl --user start tinyams-pod.service
   ```

   The pod unit starts `tinyams-api.service` and `tinyams-web.service`. All three have
   `WantedBy=default.target`, so they start at boot.

5. Check:

   ```bash
   systemctl --user status tinyams-pod.service tinyams-api.service tinyams-web.service
   curl -sI --compressed http://127.0.0.1:8080/data.js
   curl -s http://127.0.0.1:8080/api/planes | head -c 200
   ```

To validate the Quadlets without installing them:

```bash
QUADLET_UNIT_DIRS=$PWD/deploy/quadlet /usr/libexec/podman/quadlet --user --dryrun
```

## Update

```bash
git pull
podman build --pull=newer -f deploy/Containerfile.api -t localhost/tinyams-api:latest .
podman build --pull=newer -f deploy/Containerfile.web -t localhost/tinyams-web:latest .
systemctl --user restart tinyams-pod.service
```

The `tinyams-parked` volume survives restarts and rebuilds.

## Notes

- `PublishPort=8080:8080` listens on every interface. Use `127.0.0.1:8080:8080` when a reverse proxy
  or tunnel on the same host is the only client, or remove `PublishPort` when the proxy reaches the pod
  over a Podman network.
- Run server.py outside a container as before: `python3 server.py`. Without `PARKED_DIR`, `parked.json`
  stays next to `server.py`.
