# Before you start the API server

The CLI is a tool you run. The API server is a service you expose.

## What the shipped defaults already do

`config.yaml.example` (the committed template — `cp` it to `config.yaml` and edit it) ships with:

```yaml
api_key: ""
api:
  host: "127.0.0.1"
  port: 8080
```

`api.py` refuses to start while `api_key` is empty or still equal to the placeholder value it recognizes, and it binds to loopback by default. That closes the two failure modes this page used to warn about — you can no longer accidentally run an unauthenticated-in-practice API reachable from every interface just by leaving the shipped config untouched.

It does **not** make the API safe to expose once you do configure a real key and a reachable bind address. That's still equivalent to root on your Proxmox estate, and everything below still applies.

## What that control plane can do

The API exposes LWS functionality, which is to say: create, start, stop, reboot and **destroy** LXC containers, scale their resources, take and restore snapshots, migrate containers between hosts, run arbitrary commands inside containers, manage Docker workloads, and operate on the Proxmox hosts themselves.

Access to it is equivalent to root on your Proxmox estate, because that is what it drives over SSH.

## The minimum before starting it

```yaml
api_key: "<32+ random characters, generated>"
api:
  host: "127.0.0.1"          # already the default; change deliberately
  port: 8080
  debug: false               # already the default; never true outside development
  allowed_origins:           # the real UI origin only
    - "http://localhost:8080"
```

The only thing you actually *have* to do is generate a real `api_key` — the server won't start without one. Everything else here is what to check before you change a default, in order of value:

1. **Bind to localhost or a private interface.** If it must be reachable, put it behind a reverse proxy that terminates TLS and authenticates before the request arrives
2. **Generate a real key**, at least 32 random characters, and rotate it. `X-API-Key` is a bearer secret: whoever holds it is an operator
3. **Restrict `allowed_origins`.** A permissive CORS setting on this API means any page a browser visits can attempt calls with the user's credentials
4. **Never enable `debug` on a reachable instance**
5. **Add rate limiting** at the proxy. The README recommends it, and it is not in the application

## The web UI and Swagger

The API server serves `ui.html` at its root, and Swagger at `/api/v1/docs`.

That is convenient and it means **the root URL of an exposed API server is a usable interface for it**, and `/api/v1/docs` is a complete, interactive map of everything the API can do. Both are gated by the same key, so both matter when deciding where to bind.

Opening `ui.html` from the filesystem is documented as an alternative, with the caveat that `file://` origins can hit CORS. Serving it through the API is the recommended path, and it is also the one where your `allowed_origins` setting actually applies.

## Credentials in config.yaml

The regions block holds SSH access to every Proxmox host:

```yaml
regions:
  eu-south-1:
    availability_zones:
      az1:
        host: proxmox1.example.com
        user: root
        ssh_password: password
```

`ssh_password` is the only option: LWS authenticates over SSH via `sshpass`, and there is currently no SSH key-based auth and no environment-variable or vault indirection — the value above is read as a literal string. That's a real limitation, not a choice to configure around.

Whatever you choose, `config.yaml` ends up holding root access to your hypervisors:

```bash
chmod 600 config.yaml
```

and it never goes in a repository. This is the file to check first if the machine running LWS is shared.
