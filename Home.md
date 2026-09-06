# LWS Wiki

One CLI over three planes: Proxmox hosts, LXC containers and Docker, with an AWS-shaped vocabulary of regions, availability zones and instance sizes. Plus a REST API, a web UI and Swagger.

The [documentation site](https://fabriziosalmi.github.io/lws/) is the reference: [getting started](https://fabriziosalmi.github.io/lws/getting-started), the [CLI reference](https://fabriziosalmi.github.io/lws/cli-reference), the [API reference](https://fabriziosalmi.github.io/lws/api-reference), [configuration](https://fabriziosalmi.github.io/lws/configuration) and [architecture](https://fabriziosalmi.github.io/lws/architecture). This wiki covers the model behind the commands and the decisions the reference leaves to you.

## Pages

- **[Before you start the API server](Before-The-API)**: two defaults in the shipped config that must be changed first. Read this before `python3 api.py`
- **[The command model](The-Command-Model)**: why the vocabulary is AWS-shaped, and what maps to what
- **[Destructive operations](Destructive-Operations)**: what LWS can undo, what it cannot, and what to run first
- **[FAQ](FAQ)**

## Read this before running the API

The shipped `config.yaml` contains:

```yaml
api_key: "my-secure-api-key"   # a placeholder, published in this repository
api:
  host: "0.0.0.0"              # every interface
```

Starting the API server without changing both means an endpoint that drives `pct`, `docker` and SSH on your hypervisors, reachable from every interface, protected by a key anyone can read on GitHub.

Neither default is wrong on its own. Together they are the thing to fix before anything else. See [Before you start the API server](Before-The-API).

## What it is for

Managing a small Proxmox estate the way you would manage cloud infrastructure: one command shape across hosts, containers and the Docker workloads inside them, executed locally or over SSH.

It is a wrapper with opinions, and the opinions are the value: `micro` to `x-large` instance sizes, regions and availability zones over your actual hosts, and scaling recommendations from observed usage.
