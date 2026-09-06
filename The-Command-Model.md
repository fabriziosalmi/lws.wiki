# The command model

LWS borrows the AWS vocabulary deliberately. Once you see the mapping, most of the CLI stops needing to be looked up.

## Three planes

| Plane | What it manages | Runs through |
| --- | --- | --- |
| **Proxmox** | The hosts: monitoring, cluster operations, templates, firewall rules, host backups | SSH to the host |
| **LXC** | The containers: lifecycle, resources, snapshots, network, volumes, migration, cloning, command execution | `pct` on the host |
| **Docker** | Workloads inside containers: install, run, compose, logs, updates | Docker inside the container |

Docker sits **inside** LXC, which is the layering that explains commands that look redundant. Installing Docker is an operation on a container; running a container is an operation on Docker inside it.

## Regions and availability zones are your hosts

```yaml
regions:
  eu-south-1:
    availability_zones:
      az1: { host: proxmox1.example.com, user: root }
      az2: { host: 172.23.0.2,           user: root }
  eu-central-1:
    availability_zones:
      pve-rhine: { host: pve-rhine.example.com, user: root }
```

A **region** is a grouping you invent. An **availability zone** is one Proxmox host. There is nothing physical enforcing the analogy: it is a naming scheme that lets you say "this container belongs in eu-central-1" instead of memorising hostnames.

Two consequences worth knowing:

- **The grouping is only as meaningful as you make it.** Two AZs on the same physical machine give you the vocabulary of redundancy without any of it
- **Mixed access is normal.** The shipped example has a public FQDN, a VPN address, a `.local` name and a LAN address side by side, which is what a real homelab looks like

## Instance sizes

```yaml
instance_sizes:
  micro:   { memory: 512,  cpulimit: 1, storage: local-lvm:4 }
  small:   { memory: 1024, cpulimit: 1, storage: local-lvm:8 }
  mid:     { memory: 2048, cpulimit: 2, storage: local-lvm:16 }
  large:   { memory: 4096, cpulimit: 2, storage: local-lvm:32 }
  x-large: { memory: 8192, ... }
```

The value is not the numbers, it is that **"give me a small one" becomes a decision made once**. Edit these to match what your hardware and your workloads actually want, and the sizes stop being AWS cosplay and start being your capacity policy.

## The verbs that matter

Reading and reporting, all safe:

```sh
lws lxc resources        # live CPU, memory, disk
lws lxc report           # comprehensive status report
lws lxc scale-check      # scaling recommendations from observed usage
lws lxc health-check     # detect issues, with automatic detection
lws sec scan             # security audit on containers
```

Those five are the ones to learn first. `scale-check` and `health-check` in particular are the difference between operating the estate and reacting to it.

## Scaling thresholds

The `scaling` block in `config.yaml` sets thresholds for host and container CPU, memory and storage, plus limits and general options.

That block is what turns `scale-check` from a generic opinion into advice about your environment. Tune it before trusting the recommendations, and remember it describes **when to suggest**, not when to act: LWS recommends, you decide.

## Local and remote

Every operation runs locally or over SSH. Which one you get depends on `use_local_only` and on the host the command targets.

The practical implication: LWS on a laptop and LWS on the Proxmox host itself behave the same way, which makes it reasonable to keep the config in one place and run it from wherever you are.
