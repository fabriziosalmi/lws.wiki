# Destructive operations

LWS puts create, destroy, migrate and scale behind short commands. That is the point, and it is also why the safety habits matter more than they would with `pct` directly, where the friction does some of the work.

## What is destructive

| Command family | What it does |
| --- | --- |
| `lxc terminate` / destroy | Removes a container. The disk goes with it |
| `lxc migrate` | Moves a container between hosts |
| `lxc scale` | Changes CPU, memory or storage on a live container |
| Snapshot restore | Discards everything since the snapshot |
| Docker application update | Replaces the running image |
| Host cluster operations | Start, stop, restart at the cluster level |

## Before anything destructive

```sh
lws lxc snapshot-add <id> <name>        # cheap, instant, local
lws lxc backup-create <id>              # slower, survives the host
```

A snapshot protects against the operation going wrong. A backup protects against the **host** going wrong. They are not substitutes, and before a migration you want the second one.

## Before scaling

```sh
lws lxc scale-check
```

It reads observed usage against the thresholds in `config.yaml` and recommends. Two reasons to run it rather than guessing:

- **Scaling down is the risky direction.** Shrinking memory on a container that needed it produces an out-of-memory kill later, when nobody connects it to your change
- **The recommendation is auditable.** "scale-check said so, here is the report" is a better record than a decision made from a dashboard glance

## Before migrating

Migration touches two hosts and the network between them. Check both ends first:

```sh
lws lxc health-check      # the container is in a state worth moving
lws px <host-cmds>        # both hosts have room
lws lxc backup-create     # because migration is the operation with two failure domains
```

## Running commands inside containers

Command execution inside containers is one of the most useful features and the one with the least protection: it runs what you give it, as root, inside the container.

The habit worth keeping: **test on one container before running across many**. LWS makes fan-out easy, which makes a wrong command easy at scale.

## Health and security checks are cheap

```sh
lws lxc health-check
lws sec scan
```

Neither changes anything. Both are worth putting on a schedule rather than running after an incident, and `health-check` includes automatic issue detection, so it is more useful than a manual look.

## The reporting habit

```sh
lws lxc report
```

Generates a comprehensive report of container status and resources. Run it before a change and keep the output. It is the cheapest possible before-and-after, and on an estate managed by one person it is often the only record that exists.

## One rule that covers most of it

The commands that read are safe and the commands that write are not, and LWS deliberately makes them look the same length. Before a write, take the snapshot. It costs seconds and it is the only step on this page that undoes a mistake rather than merely documenting it.
