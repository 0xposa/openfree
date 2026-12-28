<div align="center">

# Openfree

**OpenCode, without the free model daily wall.**

Cloudflare WARP identities rotate automatically when the limit hits,
so OpenCode keeps running.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Termux%20%7C%20Linux%20%7C%20Windows-blue.svg)](#install)
[![Root](https://img.shields.io/badge/Root-not%20required-brightgreen.svg)](#install)

</div>

> Openfree is a wrapper. The real OpenCode must already be installed,
> Openfree rides on top of it and handles the WARP lane.

## Install

### Linux, macOS, Termux

The main lane. WARP runs as a local proxy for OpenCode only,
no root and no systemd needed.

```sh
curl -fsSL https://raw.githubusercontent.com/0xposa/openfree/main/get.sh | bash
opencode
```

On Termux, install the real OpenCode first if you do not have it:

```sh
pkg install opencode
```

### Linux with systemd (Ubuntu, WSL2, servers)

WARP in TUN mode, all traffic rides the tunnel. Needs root and
systemd. Do not use this lane on Termux or Debian proot.

```sh
curl -fsSL https://raw.githubusercontent.com/0xposa/openfree/main/install.sh | bash
opencode
```

### Windows (no admin, no WSL)

In PowerShell:

```powershell
irm https://raw.githubusercontent.com/0xposa/openfree/main/get.ps1 | iex
oc
```

On Windows the command is `oc`, not `opencode`.
Health check with `oc-status`, full diagnostics with `oc-doctor`,
stop the lane with `oc-stop`.

## How it works

1. You type `opencode`, the Openfree wrapper answers first.
2. The wrapper starts userspace WARP behind a local proxy on
   `127.0.0.1:8789`.
3. The real OpenCode is launched through that proxy.
4. When the free model daily limit hits, the WARP identity rotates,
   the exit address changes, and OpenCode keeps going.

## Menu

Run `opencode` with no arguments to open the main menu.
Start, stop, status, diagnostics, and manual rotation live there.

## Also inside

**zycron-ai**, a local first AI chat and coding agent with free
model routing. See the `zycron-ai` folder.

## Uninstall

```sh
curl -fsSL https://raw.githubusercontent.com/0xposa/openfree/main/uninstall.sh | bash
```

## Honest notes

1. Unlimited here means WARP identity rotation, not an official
   promise from OpenCode.
2. The models are still the free OpenCode Zen models, not paid
   models and not real Claude.
3. The `warp-minimal` binary is about 12 MB and cannot be read
   line by line. Everything else is open scripts you can read.
