# FAQ

### Is it safe to run `python3 api.py` as documented?

Safer than it used to be: `api.py` now refuses to start unless `api_key` is set to a real, non-placeholder value, and `api.host` defaults to `127.0.0.1` (loopback). That said, "it starts" isn't the same as "it's safe to expose" — see [Before you start the API server](Before-The-API) before binding it anywhere but loopback.

### Where should the API bind?

`127.0.0.1`, or a private address. If it has to be reachable, put a reverse proxy in front that terminates TLS and authenticates, and add rate limiting there since the application does not have it.

### What can someone do with my API key?

Everything LWS can do: create, destroy, scale, snapshot, migrate containers, run arbitrary commands inside them, manage Docker workloads and operate on the Proxmox hosts. It is equivalent to root on the estate.

### Should I use `ssh_password` in config.yaml?

It's the only option today — LWS authenticates over SSH via `sshpass`, and there's no SSH key-based auth or environment-variable/vault indirection built in. Whatever password you put there is read as a literal string, so `chmod 600 config.yaml` and never commit it (it's `.gitignore`d; `config.yaml.example` is the committed template).

### What are regions and availability zones actually?

A naming scheme you invent over your own hosts. A region is a grouping, an AZ is one Proxmox host. Nothing enforces the analogy, so two AZs on the same physical machine give you the vocabulary of redundancy and none of the substance.

### Can I change the instance sizes?

Yes, and you should. `micro` through `x-large` in `config.yaml` are defaults, and editing them to match your hardware turns them from AWS cosplay into your capacity policy.

### How do I know whether to scale a container?

`lws lxc scale-check`, which reads observed usage against the thresholds in the `scaling` block. Tune those thresholds before trusting it, and note that scaling **down** is the risky direction: too little memory produces an out-of-memory kill later that nobody connects to your change.

### What should I run before something destructive?

`lws lxc snapshot-add` always, and `lws lxc backup-create` before anything that involves a second host, such as a migration. A snapshot protects against the operation, a backup protects against the host.

### Does it work with Docker directly?

Docker is managed **inside** LXC containers: installing it, running containers, deploying compose applications, reading logs, updating images. That layering explains commands that otherwise look duplicated.

### Local or remote?

Both. Operations run locally or over SSH depending on `use_local_only` and the target host, so LWS behaves the same from a laptop or from the Proxmox host itself.

### Is there interactive API documentation?

Swagger at `/api/v1/docs` on the running server, with an Authorize button for the key. Bear in mind it is also a complete map of the API for anyone who reaches it, which is another argument for where you bind.

### How does it relate to the autoscalers?

Different jobs. LWS is a management CLI you drive. [proxmox-lxc-autoscale](https://github.com/fabriziosalmi/proxmox-lxc-autoscale) and [proxmox-vm-autoscale](https://github.com/fabriziosalmi/proxmox-vm-autoscale) are daemons that scale on their own. `lws lxc scale-check` recommends and stops there, which is the middle ground.
