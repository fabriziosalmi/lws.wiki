# LWS Wiki

One CLI over three planes: Proxmox hosts, LXC containers and Docker, with an AWS-shaped vocabulary of regions, availability zones and instance sizes. Plus a REST API, a web UI and Swagger.

The [documentation site](https://fabriziosalmi.github.io/lws/) is the reference: [getting started](https://fabriziosalmi.github.io/lws/pages/getting-started.html), the [CLI reference](https://fabriziosalmi.github.io/lws/pages/cli-reference.html), the [API reference](https://fabriziosalmi.github.io/lws/pages/api-reference.html), [configuration](https://fabriziosalmi.github.io/lws/pages/configuration.html) and [architecture](https://fabriziosalmi.github.io/lws/pages/architecture.html). This wiki covers the model behind the commands and the decisions the reference leaves to you.

## Pages

- **[Before you start the API server](Before-The-API)**: two defaults in the shipped config that must be changed first. Read this before `python3 api.py`
- **[The command model](The-Command-Model)**: why the vocabulary is AWS-shaped, and what maps to what
- **[Destructive operations](Destructive-Operations)**: what LWS can undo, what it cannot, and what to run first
- **[FAQ](FAQ)**

## Read this before running the API

`api.py` now refuses to start unless `api_key` in `config.yaml` is set to a real, non-placeholder value, and `api.host` defaults to `127.0.0.1` (loopback only) rather than every interface. Those were the two dangerous defaults this page used to warn about; both are fixed at the code level now.

That doesn't make the API safe to expose by default — it still drives `pct`, `docker` and SSH on your hypervisors with whatever key and bind address you *do* configure. See [Before you start the API server](Before-The-API) for what to check before binding it anywhere but loopback.

## What it is for

Managing a small Proxmox estate the way you would manage cloud infrastructure: one command shape across hosts, containers and the Docker workloads inside them, executed locally or over SSH.

It is a wrapper with opinions, and the opinions are the value: `micro` to `x-large` instance sizes, regions and availability zones over your actual hosts, and scaling recommendations from observed usage.
